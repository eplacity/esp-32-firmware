# Project Guidelines

## Code Style
Use C99 standard for ESP32 firmware development. Follow ESP-IDF coding guidelines and naming conventions. Reference main.c and other source files for consistent formatting.

## Architecture
This project develops firmware for ESP32 microcontrollers using the ESP-IDF (Espressif IoT Development Framework). Key components include WiFi connectivity, GPIO control, and sensor integration. The architecture follows ESP-IDF's component-based structure for modularity.

## Build and Test
- Install ESP-IDF and dependencies: `idf.py install`
- Build the project: `idf.py build`
- Flash to device: `idf.py flash`
- Monitor serial output: `idf.py monitor`
- Run tests: `idf.py test` (if test components are added)

## Conventions
- Use ESP-IDF components to organize code into reusable modules
- Configure hardware peripherals through sdkconfig rather than hardcoded values
- Implement non-blocking operations to maintain system responsiveness
- Document component interfaces in header files
- Follow FreeRTOS task management patterns for concurrent operations

For detailed ESP-IDF documentation, see https://docs.espressif.com/projects/esp-idf/en/latest/