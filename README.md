# system-flow-integrity

Handles low-level hardware interfacing, cryptographic operations, and the integrity logging required for secure system state visualization.

## Overview

`system-flow-integrity` is a low-level framework designed to monitor, measure, and log the operational integrity of a system by integrating direct hardware interfaces, complex cryptographic routines, and real-time runtime state management. It provides the foundational logic necessary for secure system state visualization and tamper detection.

## Features

*   **Hardware Interfacing:** Direct driver support for specialized System Processor Domains (SPDM) and physical I/O devices.
*   **Cryptographic Operations:** Implementation of robust memory hashing and secure cryptographic utilities required for state verification.
*   **Integrity Logging:** Functions to continuously capture and log critical system states for integrity analysis.
*   **System State Management:** Runtime structures for maintaining the volatile state of the system flow.
*   **Visualization:** Components for rendering and outputting system integrity data graphically.

## Core Components

The repository is structured around several key functional layers:

### Core & Runtime
Contains the fundamental logic and system state tracking for integrity management.
*   `src/core/`: Manages high-level system flow, hashing implementations, and runtime state.
*   `src/core/mem_hash_implementation.c`: Logic for calculating cryptographic hashes across memory space.
*   `src/core/runtime_state.c`: Tracks and maintains the current state of the system flow.
*   `src/core/video_capture_context.h`: Context management for related sensor or captured state data.
*   `src/core/fighter_common.c`: Common utilities for system process synchronization.
*   `src/core/native_lib.c`: Native library interface linking hardware and software operations.

### Drivers & Hardware Interaction
Interfaces used to communicate with and control underlying hardware components.
*   `src/drivers/witness.c`: Implementation handling specific witness chip or hardware drivers.
*   `src/wmbus_driver.c`: Driver specific handling for communication protocols (e.g., WMBUS).
*   `src/spdm/spdm_nuvoton.c`: Implementation for the Nuvoton SPDM module interface.
*   `src/spdm/spdm_crypto.c`: Dedicated module for cryptographic functions utilizing the SPDM hardware.
*   `src/spdm/spdm_common_lib.h`: Common library definitions for SPDM communications.

### Utilities & Logging
Helper functions for general system operations and data reporting.
*   `src/utils/`: Contains utility libraries for diverse tasks.
    *   `src/utils/libos_log.c`: System logging functions for recording integrity events.
    *   `src/utils/ultralog.h`: Interface for monitoring ultra-low state variables.
    *   `src/utils/cursor.h`: Utilities for hardware or graphic cursor manipulation.
    *   `src/utils/ax_check_library.c`: Library handling data checks or external assertions.
*   `src/config/recalld_config.c`: Configuration handling module for defining system parameters.

### Graphics & Network
Modules responsible for real-time visualization and external data interaction.
*   `src/graphics/`: Rendering capabilities for outputting system state.
    *   `src/graphics/doom_graphics.c`: Drawing and representation of system states.
    *   `src/graphics/fastchart_contour_render_to_image.c`: Logic for rendering graphical visualizations (e.g., scatter charts, contour maps).
*   `src/network/curl_bindings.h`: Definitions for interfacing with external network protocols (e.g., via cURL).

### APIs & Demonstration
The external entry points and example applications.
*   `src/api/jni_interface.c`: Interface handling calls from external frameworks (e.g., Java Native Interface).
*   `src/demo/boxlite_demo.c`: Sample application demonstrating the use of the system integrity framework.

## Setup

This project relies on a standard C compiler toolchain.

### Requirements
*   A C compiler (e.g., GCC or Clang).
*   Basic understanding of embedded systems interfacing and cryptographic protocols.

### Compilation (Example)
To compile the repository, you will typically use the following commands, aggregating all source files:

```bash
# Compile core components
gcc -c src/core/*.c src/drivers/*.c src/spdm/*.c src/utils/*.c \
    src/graphics/*.c src/demo/*.c src/api/*.c 
    

# Link all object files into the final executable
gcc -o system_flow_integrity ..."*.o -lm  
```

The system utilizes hardware drivers (`src/drivers/`) and software frameworks to ensure low-level control and data integrity.