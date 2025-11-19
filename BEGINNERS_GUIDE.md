# Intel Media SDK - Beginner's Guide

**Target Audience:** Developers new to this codebase, especially non-C++ programmers
**Focus:** Understanding the `sample_decode` program and building for macOS

---

## ⚠️ IMPORTANT NOTICE

**This project has been discontinued by Intel and contains known security vulnerabilities.**

Intel recommends migrating to **oneVPL (Video Processing Library)**, the successor to Media SDK. If you're starting a new project, consider using oneVPL instead. This guide is primarily for understanding legacy code or academic purposes.

---

## 1. What is Intel Media SDK?

Intel Media SDK is a software library that lets applications use Intel GPUs to accelerate video operations like:

- **Decoding** (decompressing video files to raw frames)
- **Encoding** (compressing raw video into formats like H.264, HEVC)
- **Video Processing** (resizing, color conversion, deinterlacing)

**Think of it as:** A bridge between your video application and Intel's graphics hardware, similar to how a printer driver bridges your document editor and your printer.

### Key Concepts for Non-C++ Programmers

- **API (Application Programming Interface)**: A set of functions and data structures you call from your code
- **Dispatcher**: A "traffic controller" that routes your requests to the correct implementation
- **Runtime**: The actual code that talks to the hardware
- **Codec**: A method for compressing/decompressing video (H.264, HEVC, VP9, etc.)
- **Surface**: A chunk of memory holding one video frame (like a single image from a movie)

---

## 2. Repository Structure

The codebase is organized into distinct layers:

```
IntelMediaSDK/
│
├── api/                          # PUBLIC INTERFACE
│   ├── include/                  # Header files (.h) defining the API
│   │   ├── mfxvideo.h           # Main API functions
│   │   ├── mfxstructures.h      # Data types and structures
│   │   └── mfx*.h               # Specific feature headers
│   └── mfx_dispatch/            # Dispatcher library code
│
├── _studio/                      # IMPLEMENTATION (the real engine)
│   ├── mfx_lib/                 # Core runtime library
│   └── shared/                  # Shared codec implementations
│
├── samples/                      # EXAMPLE PROGRAMS ⭐
│   ├── sample_common/           # Shared utilities (all samples use this)
│   ├── sample_decode/           # 🎯 Video decoder example
│   ├── sample_encode/           # Video encoder example
│   ├── sample_vpp/              # Video processing example
│   └── sample_multi_transcode/  # Advanced transcoding
│
├── builder/                      # Build system (CMake scripts)
├── tutorials/                    # Step-by-step learning programs (23 tutorials)
├── doc/                         # Documentation
└── tests/                       # Unit tests
```

### Understanding the Layers

1. **API Layer** (`api/`): The contract - defines what functions you can call
2. **Dispatcher** (`api/mfx_dispatch/`): The router - finds the right implementation
3. **Runtime** (`_studio/`): The worker - actually does the video processing
4. **Samples** (`samples/`): Example applications showing how to use the API

---

## 3. Deep Dive: `sample_decode`

### What Does It Do?

`sample_decode` is a command-line program that demonstrates how to:
- Read a compressed video file (H.264, HEVC, VP9, JPEG, etc.)
- Use Intel GPU to decode it into raw frames
- Output the frames (to a file, to screen, or just measure performance)

### File Organization

```
samples/sample_decode/
├── src/
│   ├── sample_decode.cpp       # Entry point, command-line parsing
│   └── pipeline_decode.cpp     # The actual decoding logic
├── include/
│   └── pipeline_decode.h       # Class definitions and configuration
└── CMakeLists.txt              # Build instructions
```

### The Three Key Files

#### 1. `sample_decode.cpp` (~37 KB)

**Purpose:** Handle user input and setup

**Key responsibilities:**
- Parse command-line arguments (which file to decode, which codec, options)
- Display help text explaining all the options
- Validate user input
- Create and configure the decoding pipeline
- Handle errors and display results

**Example usage it supports:**
```bash
# Decode H.264 file to raw YUV
./sample_decode h264 -i input.264 -o output.yuv

# Decode and display on screen
./sample_decode h264 -i input.264 -r

# Performance test (no output)
./sample_decode h264 -i input.264 -p
```

**Supported Codecs:**
- H.264/AVC (`h264`)
- H.265/HEVC (`h265`)
- MPEG-2 (`mpeg2`)
- VC-1 (`vc1`)
- VP8, VP9 (`vp8`, `vp9`)
- JPEG/MJPEG (`jpeg`)
- AV1 (`av1`)

#### 2. `pipeline_decode.h` (~13 KB)

**Purpose:** Define the decoding pipeline structure

**Key class:** `CDecodingPipeline`

**What's a pipeline?** Think of it like an assembly line:
```
Compressed Video → [DECODE] → Raw Frames → [VPP (optional)] → Output
```

**Main components:**
- `sInputParams`: All user settings (input file, codec type, output mode)
- `mfxVideoParam`: SDK parameters (resolution, frame rate, codec details)
- `MFXVideoDECODE`: The actual decoder object
- `mfxFrameSurface1`: Array of surfaces (frame buffers)
- Allocators: Objects that manage GPU/system memory

#### 3. `pipeline_decode.cpp` (~79 KB)

**Purpose:** Implement the decoding logic

**Main workflow:**
```cpp
1. Init()           // Set up decoder, allocate memory
2. RunDecoding()    // Main loop: read → decode → output
3. Close()          // Clean up resources
```

**The decoding loop (simplified concept):**
```
while (there's more video data):
    1. Read compressed data from file
    2. Find a free surface (frame buffer)
    3. Call decoder: DecodeFrameAsync()
    4. Get decoded frame: SyncOperation()
    5. Output frame (save to file or display)
    6. Mark surface as free
```

**Three Operating Modes:**
- **File output** (`-o file.yuv`): Save decoded raw frames to disk
- **Render mode** (`-r`): Display video on screen in real-time
- **Performance mode** (`-p`): Decode as fast as possible, no output

---

## 4. Dependencies and Architecture

### What `sample_decode` Needs to Run

#### Direct Dependencies

1. **sample_common library**
   - ~45 source files of shared utilities
   - Handles file I/O, memory management, rendering
   - Provides platform abstraction (Linux vs Windows)

2. **libmfx** (the dispatcher)
   - Finds and loads the appropriate runtime
   - Provides the core API functions

3. **System libraries**
   - Threading support (pthread on Linux)
   - Dynamic loading (dl on Linux)

#### Platform-Specific Requirements (Linux)

- **LibVA** (Video Acceleration API): Interface to GPU drivers
- **LibDRM** (Direct Rendering Manager): Low-level GPU access
- **Intel Media Driver**: The actual GPU driver (i965 or iHD)
- **Display libraries** (optional): X11 or Wayland for rendering

### The Runtime Stack

```
┌─────────────────────────────────┐
│     sample_decode (your app)    │  ← What you're building
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  libmfx.so (dispatcher)         │  ← Router/selector
└────────────┬────────────────────┘
             │
    ┌────────┴─────────┐
    │                  │
┌───▼──────┐    ┌──────▼─────────┐
│ libmfxhw │    │ libmfx-gen     │  ← Runtimes (choose one)
│ (legacy) │    │ (new, VPL)     │
└────┬─────┘    └──────┬─────────┘
     │                 │
┌────▼─────────────────▼─────────┐
│     LibVA (libva.so)           │  ← Linux-specific
└────────────┬───────────────────┘
             │
┌────────────▼───────────────────┐
│  Intel Media Driver (GPU)      │  ← Hardware
└────────────────────────────────┘
```

**Key insight:** On Linux, this entire stack depends on **LibVA**, which is Linux-specific. This is why macOS support is problematic (see next section).

---

## 5. Building the Code

### Build System: CMake

CMake is a cross-platform build system generator. Think of it as a "build recipe" that generates platform-specific build files.

**Basic build process:**
```bash
# 1. Create a build directory (keeps source tree clean)
mkdir build && cd build

# 2. Run CMake to configure and generate build files
cmake ..

# 3. Compile the code
make

# 4. Install (optional)
sudo make install
```

### Important CMake Options

```bash
# Build only what you need
cmake .. \
  -DBUILD_RUNTIME=ON \      # Build SDK runtime
  -DBUILD_DISPATCHER=ON \   # Build dispatcher
  -DBUILD_SAMPLES=ON \      # Build sample_decode and others
  -DBUILD_TESTS=OFF         # Skip tests (faster build)

# Specify build type
cmake .. -DCMAKE_BUILD_TYPE=Debug    # For debugging
cmake .. -DCMAKE_BUILD_TYPE=Release  # For performance
```

### What Gets Built for sample_decode

1. **sample_common** → `libsample_common.a` (static library)
2. **dispatcher** → `libmfx.so.1` (shared library)
3. **runtime** → `libmfxhw64.so.1` (shared library)
4. **sample_decode** → `sample_decode` (executable)

**Location:** After building, find `sample_decode` in `build/samples/sample_decode/sample_decode`

---

## 6. macOS Considerations

### The Disappointing Truth

**Intel Media SDK does not meaningfully support macOS.** Here's why:

#### Technical Barriers

1. **LibVA Dependency**
   - The entire runtime is built on LibVA (Video Acceleration API)
   - LibVA is a **Linux-specific** technology
   - macOS has no LibVA implementation

2. **No macOS Backend**
   - macOS has its own video acceleration APIs (VideoToolbox, AVFoundation)
   - Intel Media SDK has no integration with these APIs
   - The codebase is hardcoded for LibVA/VAAPI

3. **Driver Architecture**
   - Even if you have Intel graphics on a Mac, macOS drivers use different interfaces
   - Media SDK requires specific Intel Linux/Windows drivers

#### What the Code Shows

The build system has placeholder support for Darwin (macOS):
```cmake
# builder/FindFunctions.cmake:37-40
elseif( CMAKE_SYSTEM_NAME MATCHES Darwin )
  set( Darwin     true PARENT_SCOPE )
  set( NotLinux   true PARENT_SCOPE )
  set( NotWindows true PARENT_SCOPE )
```

**But:** No actual macOS-specific implementation exists. The code would fail at runtime.

#### What You Can Do on macOS

1. **Study the code** - You can read and understand it fine
2. **Build might partially work** - CMake might generate build files, but...
3. **Runtime will fail** - No GPU acceleration, missing LibVA, etc.

#### Alternatives for macOS

If your goal is video decoding on macOS:

- **Use FFmpeg** - Cross-platform, excellent codec support
- **Use VideoToolbox** - Apple's native hardware acceleration API
- **Use oneVPL** - Intel's successor (check for macOS support)
- **Use virtual machine** - Run Linux in a VM to use Media SDK

---

## 7. Next Steps

### If You Want to Learn More

1. **Start with tutorials** - The `tutorials/` directory has 23 progressive examples
2. **Read API documentation** - Check `doc/` folder and header comments
3. **Experiment on Linux** - Run sample_decode on an Ubuntu system with Intel GPU
4. **Trace execution** - Use debugger (gdb) to step through pipeline_decode.cpp

### Useful Commands for Exploration

```bash
# Find all decoder-related files
find . -name "*decode*" -type f

# Search for a specific function
grep -r "DecodeFrameAsync" --include="*.cpp"

# See what sample_decode links against (after building)
ldd build/samples/sample_decode/sample_decode

# List all build options
cmake .. -LH
```

### Understanding C++ Code (Quick Primer)

Even if you're not a C++ programmer, here are patterns you'll see:

```cpp
// Classes (blueprints for objects)
class CDecodingPipeline {
    // Member functions (methods)
    mfxStatus Init();
    mfxStatus RunDecoding();

    // Member variables (properties)
    MFXVideoDECODE* m_pmfxDEC;
};

// Pointers (references to memory addresses)
mfxFrameSurface1* pSurface;  // Pointer to a surface

// Status codes (error handling)
mfxStatus sts = MFX_ERR_NONE;  // MFX_ERR_NONE means success
if (sts != MFX_ERR_NONE) {
    // Handle error
}
```

---

## Conclusion

Intel Media SDK is a sophisticated, enterprise-grade video acceleration library with a well-organized codebase. The `sample_decode` program demonstrates the core decode workflow in about 115 KB of code, backed by extensive shared utilities.

**Key Takeaways:**
- 3-layer architecture: API → Dispatcher → Runtime
- Platform-specific implementations (Linux/Windows only)
- sample_decode is your best learning resource
- macOS support is not viable without major development work
- Project is discontinued - consider oneVPL for new work

**For your macOS goal:** Unfortunately, building a functional `sample_decode` for macOS would require implementing an entire new backend using macOS APIs (VideoToolbox), which is effectively a separate project. Consider using FFmpeg or VideoToolbox directly instead.

---

**Document Version:** 1.0
**Last Updated:** 2025-11-19
**Codebase:** Intel Media SDK (discontinued)
