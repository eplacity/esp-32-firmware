---
name: esp-idf
description: 'Develop ESP32 firmware using ESP-IDF. Use for creating components, configuring peripherals, building, flashing, and debugging ESP32 projects.'
argument-hint: 'Specify the ESP-IDF task, e.g., create component, build project'
---

# ESP-IDF Development

## When to Use
- Setting up new ESP32 projects
- Creating reusable components
- Configuring hardware peripherals (WiFi, GPIO, sensors)
- Building and flashing firmware
- Debugging runtime issues
- Optimizing for performance and power

## Procedures

### Project Setup
1. Install ESP-IDF: Follow https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/
2. Create project: `idf.py create-project <project-name>`
3. Configure: `idf.py menuconfig` for sdkconfig settings
4. Build: `idf.py build`

### Component Creation
1. Create `components/<component-name>/` directory
2. Add `CMakeLists.txt`:
   ```
   idf_component_register(SRCS "component.c"
                          INCLUDE_DIRS "include")
   ```
3. Add source files and headers
4. Include in main `CMakeLists.txt` if needed

### Peripheral Configuration
1. Use `menuconfig` for hardware settings
2. Initialize peripherals in code (e.g., `gpio_config()`, `wifi_init_config_t`)
3. Handle errors and edge cases

### Build and Flash
1. Build: `idf.py build`
2. Flash: `idf.py flash`
3. Monitor: `idf.py monitor` for logs

### Debugging
1. Use ESP-IDF logging: `ESP_LOGI(TAG, "message")`
2. Check FreeRTOS task states
3. Monitor memory usage with heap tracing

## References
- ESP-IDF Docs: https://docs.espressif.com/projects/esp-idf/en/latest/
- Component Examples: https://github.com/espressif/esp-idf/tree/master/examples