# Using ut-core for C/C++ Unit Tests

This guide provides a clean, reproducible way to add unit tests to a C or C++ project using `ut-core`, without exposing or copying the `ut-core` Makefile.

**You'll get:**
* A standard test directory layout you can drop into any repo.
* A `build.sh` that bootstraps + pins the `ut-core` version, then builds.
* A `Makefile` that forwards just the needed variables to `ut-core`.
* (Optional) A tiny `run_tests.sh` helper to execute the produced test binary.

**Goal:** Make tests easy to add and upgrade (bug-fixes), but safe from breaking major changes.

---

## 1) Directory Layout (Recommended)

This layout assumes your upper-level directory (one level above `test/`) contains the `build/` directory, where your libraries and final test binaries will reside.

```bash
project-root/
├─ src/                      # Your production sources (.c/.cpp)
├─ include/                  # Your headers (.h/.hpp)
├─ build/                    # Your project build output (libs, generated)
│  ├─ bin/
│  └─ lib/
└─ test/                     # Test harness lives here
   ├─ build.sh               # Bootstraps/pins ut-core + builds tests
   ├─ Makefile               # Minimal Makefile that calls ut-core Makefile
   ├─ run_tests.sh           # (Optional) Runs the built test binary
   ├─ src/                   # Test sources
   │  ├─ test_example.c
   │  └─ test_example.cpp
   └─ include/               # Test-only headers (optional)
```

---

## 2) Version Pinning Strategy (Why & How)

You want repeatable builds and safe upgrades. Two good options for pinning:

**A. Pin to a maintained minor branch/tag (e.g., `4.x`):**
* Easy to move forward for bug-fixes.
* Low risk of breaking changes.

**B. Pin to an exact commit SHA:**
* Maximum reproducibility for CI.
* Manually advance to adopt fixes.

We'll implement both in `build.sh` so you can choose by setting the `UT_CORE_REF` variable.

---

## 3) `build.sh` — Bootstrap, Pin, Build

This script ensures `ut-core` exists under `test/ut-core`, checks out a specific ref (tag/branch/commit), then calls your test Makefile.

### Usage Examples

```bash
./build.sh                 # Linux, C tests by default
./build.sh VARIANT=CPP     # Linux, C++ tests
./build.sh TARGET=arm VARIANT=CPP CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++
./build.sh UT_CORE_REF=4.x # Build using a pinned ut-core tag/branch
```

### Script Content

```bash
#!/usr/bin/env bash
set -euo pipefail

# --- Configuration ---
UT_CORE_DIR="$(dirname "$(realpath "$0")")/ut-core"
UT_CORE_REMOTE="[https://github.com/rdkcentral/ut-core.git](https://github.com/rdkcentral/ut-core.git)"
UT_CORE_REF="${UT_CORE_REF:-4.}"

TARGET="${TARGET:-linux}"
VARIANT="${VARIANT:-C}"

if [[ ! -d "$UT_CORE_DIR/.git" ]]; then
  echo "[build.sh] Cloning ut-core into $UT_CORE_DIR"
  git clone "$UT_CORE_REMOTE" "$UT_CORE_DIR"
else
  echo "[build.sh] ut-core already present at $UT_CORE_DIR"
fi

if [[ -n "${UT_CORE_REF}" ]]; then
  echo "[build.sh] Pinning ut-core to: $UT_CORE_REF"
  pushd "$UT_CORE_DIR" >/dev/null
  if git rev-parse --verify --quiet "origin/${UT_CORE_REF}" >/dev/null; then
    git fetch --depth 1 origin "$UT_CORE_REF"
    git checkout -qf "FETCH_HEAD"
  else
    git fetch --depth 1 origin "$UT_CORE_REF" || true
    git checkout -qf "$UT_CORE_REF"
  fi
  popd >/dev/null
fi

SCRIPT_DIR="$(dirname "$(realpath "$0")")"
export TARGET VARIANT

make -C "$SCRIPT_DIR" \
  UT_CORE_DIR="$UT_CORE_DIR" \
  VARIANT="$VARIANT" \
  TARGET="$TARGET" \
  CC="${CC:-}" CXX="${CXX:-}" AR="${AR:-}" LD="${LD:-}" \
  CFLAGS="${CFLAGS:-}" CXXFLAGS="${CXXFLAGS:-}" LDFLAGS="${LDFLAGS:-}"
```

---

## 4) `Makefile` — Pass Only What ut-core Needs

This Makefile defines where your sources, headers, and build outputs live, and passes them to `ut-core`.

### Makefile Content

```makefile
ROOT_DIR := $(abspath $(CURDIR)/..)
TEST_DIR := $(abspath $(CURDIR))
UT_CORE_DIR ?= $(TEST_DIR)/ut-core

# Output locations (assumed under the parent project’s build/)
BIN_DIR  ?= $(ROOT_DIR)/build/bin
LIB_DIR  ?= $(ROOT_DIR)/build/lib
INC_DIRS := $(ROOT_DIR)/build/include $(TEST_DIR)/include

# Source directories for your test code
SRC_DIRS := $(TEST_DIR)/src

# The test binary name
TARGET_EXEC ?= mytest

# Optional linking example: link against your project libraries
# Use this pattern to add libraries you want to test against.
# For example, link your core libraries with runtime path set to build/lib.
# Modify or extend as needed.
YLDFLAGS := -Wl,-rpath,$(LIB_DIR) -L$(LIB_DIR) -lxfw -lxfw_platform

VARIANT ?= C

.PHONY: all clean run

all:
	@echo "[Makefile] Building tests with ut-core (VARIANT=$(VARIANT))"
	$(MAKE) -C $(UT_CORE_DIR) \
	  VARIANT=$(VARIANT) \
	  SRC_DIRS='$(SRC_DIRS)' \
	  INC_DIRS='$(INC_DIRS)' \
	  TARGET_EXEC='$(TARGET_EXEC)' \
	  YLDFLAGS='$(YLDFLAGS)' \
	  BIN_DIR='$(BIN_DIR)'

run: all
	$(BIN_DIR)/$(TARGET_EXEC)

clean:
	@echo "[Makefile] Cleaning local artifacts"
	@rm -rf $(BIN_DIR)/$(TARGET_EXEC)
```

### Variable Meanings

| Variable | Description |
| :--- | :--- |
| **SRC_DIRS** | Directory containing your test sources (e.g., `test/src`). |
| **INC_DIRS** | Include paths for your project (`build/include`) and your test-only headers. |
| **TARGET_EXEC** | The name of your produced test binary (e.g., `mytest`). |
| **YLDFLAGS** | Example pattern for linking in your libraries (e.g., `-lxfw -lxfw_platform`) and defining runtime path. |
| **BIN_DIR** | Where your test binary will be placed (assumed under your upper-level `build/bin`). |
| **VARIANT** | Set to `C` or `CPP` to switch between C and C++ builds. |

---

## 5) (Optional) `run_tests.sh`

This helper script executes the `build.sh` script, then runs the generated test binary.

```bash
#!/usr/bin/env bash
set -euo pipefail

VARIANT=${VARIANT:-CPP}

"$(dirname "$0")"/build.sh VARIANT="$VARIANT" "$@"

BIN_DIR="$(realpath "$(dirname "$0")/../build/bin")"
TARGET_EXEC=${TARGET_EXEC:-mytest}

"$BIN_DIR/$TARGET_EXEC"
```

---

## 6) Writing Tests

### Example C Test

Uses the built-in `ut.h` from `ut-core`.

```c
#include <ut.h>
#include "your_header.h"

TEST(power_on)
{
    int rc = power_on();
    ASSERT_EQ(rc, 0);
}
```

### Example C++ Test (GTest-style)

Uses Google Test syntax, which is supported by `ut-core` in C++ mode.

```cpp
#include <gtest/gtest.h>

// Include your project header(s) as needed
#include "Device.hpp"

// Simple example mirroring ut-core's CPP/GTest style
TEST(DeviceSuite, Initializes)
{
    Device d;
    EXPECT_TRUE(d.init());
}

// Another small sample to show EXPECT/ASSERT usage
TEST(MathSuite, Adds)
{
    int a = 2, b = 3;
    EXPECT_EQ(a + b, 5);
}
```

---

## 7) Quick Start

To begin, navigate to your `test` directory and run the scripts:

```bash
cd test
./build.sh                 # C tests by default
./build.sh VARIANT=CPP     # C++ tests
./build.sh UT_CORE_REF=0123abcd  # Use a specific ut-core commit
./run_tests.sh             # Run test binary
```
