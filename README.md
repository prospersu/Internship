# Squealing Pig Model - Hardware Systems

This repository contains the hardware design, implementation, and documentation for the "Squealing Pig Model", a project for the University of Sydney's Veterinary School. This `README` focuses specifically on the hardware components and integration, which were my primary responsibility.

The project's goal was to create an interactive training tool with two main hardware-driven functionalities:
1.  **Locomotion:** A remote-controlled mobility platform.
2.  **Squealing:** A pressure-sensitive system to detect a snare on the pig's snout and trigger a sound.

---
## Hardware Architecture

The system is divided into two primary hardware subsystems, both orchestrated by a central microcontroller.

| Subsystem | Core Components | Function |
| :--- | :--- | :--- |
| **Mobility System** | Children's Ride-On Car (Motors, Chassis, Steering), Custom Wooden Platform, Medium-Size Wheels | Provides robust, remote-controlled, multi-directional movement. |
| **Squealing System** | Arduino Uno R4 WiFi (Microcontroller), Long Thin-Film Pressure Sensor, Bluetooth Module | Detects pressure from a snare on the snout and sends a wireless signal to trigger the sound. |
| **Obstacle Avoidance** | Ultrasonic Sensors | Enables the model to detect and avoid obstacles for autonomous movement. |

---

## Design & Implementation

The hardware development involved prototyping, component testing, and integrating off-the-shelf parts to create a cost-effective and robust final model.

### Mobility Platform
The initial plan for a fully custom-built platform was pivoted to a more practical solution.

-   **Base:** We adapted a children's ride-on car, stripping it down to its core motor, steering system, and wireless control circuits.
-   **Chassis:** A custom wooden box platform was built to hide all motors and wiring, providing a clean appearance.
-   **Mounting:** The pig model's legs were modified with thread inserts, allowing it to be securely and removably screwed onto the platform.
-   **Modifications:** The car's steering system was lowered for stability, and the original "bucky" wheels were replaced with more aesthetically suitable medium-sized wheels.
-   **Assembly:** In the final prototype, all control circuits were hidden inside the pig model's body for better cable management and a professional finish.

### Squealing Mechanism
This system was designed for sensitivity, flexibility, and easy maintenance.

-   **Component Selection:** After testing both dot and long pressure sensors, the long thin-film sensor was chosen for its superior outcome in detecting the snare.
-   **Microcontroller:** An **Arduino** processor serves as the "brain" of the squealing system.
-   **Mounting:** The pressure sensor was fixed to the pig's skull model using Velcro and screws. This method allows the client to easily adjust the sensor's position or remove it for maintenance.
-   **Connectivity:** The Arduino reads data from the sensor and uses its built-in Bluetooth capability to send a signal to an Android app, which then plays the sound.

---

## Hardware Challenges & Evaluation

| Challenge | Description | Status / Solution |
| :--- | :--- | :--- |
| **Sensor Sensitivity** | The initial sensors lacked the required sensitivity to reliably detect the snare. | Addressed by testing and selecting the long thin-film sensor, which provided a better outcome. |
| **Mobility Drivetrain** | An early prototype's belt driver had a tendency to loosen, affecting movement. | Mitigated by pivoting to the pre-built, reliable gearbox and motor system from the ride-on car. |
| **Aesthetics vs. Function** | The ideal (smaller) middle wheels were not used due to time constraints, so larger wheels were kept on the prototype. | The system is functional, but this is a key area for future aesthetic improvement. |

The project successfully achieved its primary hardware objectives: reliable auto-mobility and a functional, pressure-activated squealing response.

---
## Future Hardware Improvements

Based on the project's conclusion, the following hardware enhancements are recommended:
1.  **Refine Wheels:** Source and integrate smaller, more aesthetically appropriate middle wheels to improve the model's realism.
2.  **Upgrade Sensor:** Research and integrate a more sensitive sensor to further refine the squealing response and detection accuracy.
3.  **Integrate Controls:** Fully integrate the remote-control movement with the Arduino app, which was prototyped but failed due to unexpected errors.
