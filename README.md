# domain-architect

A comprehensive framework for defining software domain boundaries, managing complex permissions, and implementing policy-based capability testing.

`domain-architect` provides the foundational components necessary for building robust, policy-driven software systems. It addresses the challenges of defining logical boundaries (domains), enforcing fine-grained security and permissions, and validating system capabilities through structured modeling and automated testing.

## Features

*   **Domain Modeling:** Tools for establishing and managing precise software domain boundaries using defined concepts and models (e.g., `proteinview`, `cpu`).
*   **Capability Management:** Frameworks for defining, assessing, and managing specific operational capabilities within a system (`ganglion_capability`).
*   **Permission & Policy Enforcement:** Advanced mechanisms for managing complex permissions and policies necessary for system governance (`sandbox_policy_builder`, `permission_event_handler`).
*   **Architectural Specification:** Core tools for defining and testing architectural contracts and relationships (`architecture_spec`, `bridge_contract`).
*   **Capability Testing:** Extensive testing utilities that allow for the verification of system behavior under specific access and policy conditions (`schema_barrier_tests`, `luksbox_mount_tests`).
*   **System Integration:** Modules for handling external data, API interactions, and internal command execution (`chat_repository`, `moe_layer`).

## Core Concepts

### Domain Boundaries
The framework centers on separating system functionalities into distinct domains, allowing for localized permission and policy control. This approach facilitates maintainability and clarity in complex applications.

### Policy-Based Capability Testing
Capabilities are not merely existence flags; they are managed under complex policies. The system implements mechanisms (`agent_traits`, `domain_blocker`) to ensure that all actions respect these policies, testing capabilities against established organizational or security rules.

### Dynamic Execution & Orchestration
The framework includes specialized functions for execution flow and dynamic configuration. This covers command handling, searching strategies, and result aggregation:
*   **Beam Search and Pathfinding:** Algorithms for intelligent execution path discovery (`beam_search`).
*   **Compound Commands:** Logical grouping and execution sequences for complex tasks (`compound_commands`).
*   **Action Traits:** Defining generalized behaviors for roles and entities (`action_traits`).

## Getting Started

Due to its complexity, deployment specifics are handled through modular composition of the source code.

### Setup

This repository implements core logic primarily in Rust, focusing on strong type systems and performance in capability and domain calculation.

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jbergen1231/domain-architect.git
    cd domain-architect
    ```

2.  **Build:** Compile the core library and executables using standard Rust tooling:
    ```bash
    cargo build --release
    ```

## File Structure Overview

The system is organized to separate core architecture logic, specialized domain modeling, policy enforcement, and testing utilities:

*   **`src/`**: Contains all source code, subdivided into feature modules:
    *   `src/core/`: Definitions for essential logical structures, capabilities, and architectural specifications.
    *   `src/model/`: Domain-specific object definitions (e.g., `cpu`, `proteinview`, `pricing_calculator`).
    *   `src/api/`: Components handling external communication and interface contracts (e.g., `chat_repository`, `bridge_contract`).
    *   `src/utils/`: General-purpose helper functions for parsing, measurements, and display logic (e.g., `option_parser`, `metric_value`).
    *   `src/db/`: Handles database layer interactions and testing (`pgwire_tests`, `node_db_pg_handler`).
*   **`src/tests/`**: Dedicated directories for rigorous testing routines ensuring policy adherence and functionality verification (e.g., `compilation_database_tests`, `jsdoc_checker_tests`).
*   **`dockerfile`**: Provides the optimized environment for containerizing the framework.
*   **`gnu_affero_license.txt`**: Details the terms and conditions for using the framework code.