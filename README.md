# state-renderer

State-renderer is a unified, modular framework designed for managing complex dynamic application states, scheduling synchronized visual scenes, and controlling runtime interactions through an integrated rendering engine. It serves as the core system for orchestrating state-driven visualizations and complex workflows.

## Features

- **Unified Rendering Engine**: Provides a cohesive method for processing and visualizing application states across different components.
- **Dynamic State Management**: Core functionality for tracking, managing, and updating complex application states.
- **Scene Scheduling**: Implements sophisticated timing mechanisms (`scene_scheduler.swift`) to sequence and schedule visual events based on state changes.
- **Runtime Interaction Control**: Includes modules for controlling external interactions, such as automated browser actions and XHR tracking.
- **Configuration Management**: Uses manifest files to define operational rules and system requirements.
- **Workflow Execution**: Supports system operations, including story running, recording render commands, and package and tool management.
- **Debug Visualization**: Provides overlay views and specialized views for debugging and inspection of the rendering pipeline.

## Installation

This project is primarily written in Swift and is designed to be compiled within an Xcode environment.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/brzdev870/state-renderer.git
   cd state-renderer
   ```

2. **Build the project:**
   Navigate to the project directory and build the workspace configuration defined in `project.pbxproj`.

   *Note: Specific dependencies (e.g., Swift Package Manager dependencies or environment setup) should be confirmed within the repository's configuration settings.*

## Usage

The framework is utilized by defining application states and registering rendering or time-bound events.

- **State and Scene Orchestration**: The system manages application status (`app_state.swift`) and utilizes the scene scheduler (`scene_scheduler.swift`) to precisely determine when visual scenes are displayed, controlled by rules defined in `rules_manifest.toml`.
- **Runtime Execution**: Functions allow for tracing and controlling external execution, enabling features such as browser automation (`browser_login_scripts.swift`) or specialized tool store functions (`tool_store.swift`).
- **Rendering Pipeline**: The `engine_renderer.swift` acts as the unified API for directing how managed states are converted into visual outputs (`matrix_row_view.swift`, `debugoverlayview.swift`).