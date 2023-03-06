# embsw-obd-cheetah


1. .devcontainer.
1. .vscode.
1. Drivers.
   - stm32f7 HAL Drivers 
1. FATFS.
   - App, Target - unknown
1. LCSApp.
     - common 
     - dumper 
     - excavator 
     - gtruck 
     - loader 
     - tripper 
1. LCSAte/gpio.
   - python file -> to test through UART
1. LCSBoot.
   - Bootloader
1. LCSBsp.
   - unknown
1. LCSGraphics.
    - Display
       | Header | Header | Header |
       | ------ | ------ | ------ |
       | common | common_windows, common_images, common_font | common screens
                                                               -  **Eg** 
                                                                 1. admin window 
                                                                 1. communication window
                                                                 1. display_common_screen_interface
                                                                 1. display_device_information_window
                                                                 1. display_device_setup
                                                                 1. diagonastic_window
                                                                 1. load_calibration_window
                                                                 1. display_main |

       | Dumper | app_images, app_windows | application related images, application specific screens |
       | excavator | app_images, app_windows | application related images, application specific screens |
       | gtruck | app_images, app_windows | application related images, application specific screens |
       | loader | app_images, app_windows | application related images, application specific screens |
       | tipper | app_images, app_windows | application related images, application specific screens |
    - lv_simulation
      - old design, code blocks project folder
    - lvgl_Repository
      - lvgl driver files
    - lv_config
      - display related configurations header file **Eg** default values of lvgl widgets
1. LCSUtils.
    | console | unknown |
    | ------- | ------- |
    | fsm | unknown |
    | logging | unknown |
    | swo | swo printf files |
1. Middlewares.
   - free RTOS related drivers & others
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