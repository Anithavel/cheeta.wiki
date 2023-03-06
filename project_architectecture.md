


1. .devcontainer.
1. .vscode.
1. Drivers.
   - stm32f7 HAL Drivers 
1. FATFS.
   - App, Target - will update
1. LCSApp.
     - common 
       - common settings - storing, validating, FRAM, Read and write of common screen variables ( Device setup, Diagnostic, COM, Admin, Device information )
       - Can - Driver file 
       - Cli - C file to test Hardware peripherals through the UART 
       - Display - Drivers 
       - Fram - Drivers 
       - RTC - Drivers
       - SDcard - Drivers
       - Touch - Drivers 
       - USB - Drivers 
       - Utils - Drivers
     - dumper 
     - excavator 
     - gtruck 
       - Analog.c -> Application functions (weight calculation functions, application logic, FRAM read & write)
       - Core.c -> Src, Inc ( main.c, controller specific C and header files )
       - metal.c -> Event based (number of events differ)
       - wt_sensors - used only in gtruck
     - loader 
     - tipper 
1. LCSAte/gpio.
   - python file -> to test through UART
1. LCSBoot.
   - Bootloader (copies hex file from USB into flash)
1. LCSBsp.
   - will update
1. LCSGraphics.
    - Display
       | common | common_windows, common_images, common_font | common screens - admin window, communication window, display_common_screen_interface, display_device_information_window, display_device_setup, diagonastic_window, load_calibration_window, display_main |
       | ------ | ------ | ------ |
       | Dumper | app_images, app_windows | application related images, application specific screens |
       | excavator | app_images, app_windows | application related images, application specific screens |
       | gtruck | app_images, app_windows | application related images, application specific screens - display_app_setup_window, display_calibration_setup, display_images, display_main_window, display_menu_window, display_multi_language, display_pop_up_window, display_public_interface, display_setup_window, display_splash_window |  |
       | loader | app_images, app_windows | application related images, application specific screens |
       | tipper | app_images, app_windows | application related images, application specific screens |
    - lv_simulation
      - code blocks project (graphic simulation) folder
    - lvgl
      - lvgl driver files
    - lv_config
      - display related configurations header file. **Eg:** default values of lvgl widgets.
1. LCSUtils.
    - console - will update
    - fsm - will update 
    - logging - will update
    - swo - swo printf files
1. Middlewares.
   - Baremetal concepts used (RTOS not used)
1. Sphinx - documentation generator files. 
   - static
   - api
   - .gitignore
   - conf
   - Doxyfile.in
   - index 
   - make 
   - makefile   
1. USB_DEVICE.
   - USB driver files 
1. USB_HOST.
   - USB driver files