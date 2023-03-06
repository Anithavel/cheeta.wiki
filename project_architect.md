# embsw-obd-cheetah


1. .devcontainer.
1. .vscode.
1. Drivers.
1. FATFS.
1. LCSApp.
     - common 
     - dumper 
     - excavator 
     - gtruck 
     - loader 
     - tripper 
1. LCSAte/gpio.
1. LCSBoot.
1. LCSBsp.
1. LCSGraphics.
:::mermaid
project_architect
    Creature <|-- Superman
    Creature <|-- Vampire
    Creature <|-- Diavolo
    Creature: +int size
    Creature: +int weight
    Creature: +isBenign()
    Creature: +power()
    class Display{
        +String currentName
        +fly()
        +heal()
    }
    class Vampire{
        -int age
        -canBite()
    }
    class Diavolo{
        +bool is_serving
        +heat()
    }
:::
1. LCSUtils.
1. Middlewares.
1. Sphinx.
1. USB_DEVICE.
1. USB_HOST.