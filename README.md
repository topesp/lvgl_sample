# LVGL Sample for ESP32

This project demonstrates the implementation of LVGL (Light and Versatile Graphics Library) on ESP32, featuring a dynamic temperature display interface.

## Demo Screenshot

![Temperature Display Demo](ps/IMG_0332.jpg)

*The image shows the real-time temperature display running on an ESP32 development board*

## Overview

This sample project showcases:
- Real-time temperature display using LVGL
- FreeRTOS task management
- Double-buffered display handling
- Thread-safe GUI updates using semaphores

## Project Structure

```
lvgl_sample/
├── components/            # External components
│   ├── lvgl/             # LVGL library
│   └── lvgl_esp32_drivers/ # ESP32-specific display drivers
├── main/                 # Main application code
│   ├── CMakeLists.txt   # Component make file
│   └── main.c           # Application source code
├── CMakeLists.txt       # Project make file
└── sdkconfig            # ESP-IDF configuration
```

## Features

- Real-time temperature display
- Configurable update interval (currently set to 1 second)
- Thread-safe GUI updates
- Support for various display controllers
- Configurable for both monochrome and color displays

## Prerequisites

- ESP-IDF development framework
- LVGL v7.0 or later
- Compatible display hardware
- ESP32 development board

## Building and Running

1. Set up ESP-IDF environment:
   ```bash
   . $HOME/esp/esp-idf/export.sh
   ```

2. Clone the repository:
   ```bash
   git clone https://github.com/topesp/lvgl_sample.git
   cd lvgl_sample
   ```

3. Build the project:
   ```bash
   idf.py build
   ```

4. Flash to your ESP32:
   ```bash
   idf.py -p [PORT] flash monitor
   ```

## Hardware Configuration

The project supports various display controllers. Configuration can be adjusted through ESP-IDF's menuconfig system:

```bash
idf.py menuconfig
```

Navigate to "Component config" -> "LVGL TFT Display" to configure your specific display settings.

## Customization

The temperature display example can be customized by:
1. Modifying update intervals in `update_temperature_task`
2. Adjusting the display layout in `create_demo_application`
3. Implementing real sensor readings instead of simulated values

## Contributing

Contributions are welcome! Please feel free to submit pull requests.

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- LVGL Project: https://lvgl.io/
- ESP-IDF Framework: https://github.com/espressif/esp-idf
