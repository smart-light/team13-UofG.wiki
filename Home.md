Welcome to the smartLight wiki!
Here you will find all documentation and relevant information about the smartLight, which provide QT GUI controlling the RGB light and ambient light sensor limiting emitted light density according to the environment light. 

There are two sections- software section and hardware section. This help readers to understand clearly.

# **SMART LIGHT**
_A QT GUI based adaptive light application._

## Project Introduction
The purpose of the project is to design a smart light that could be interesting to play with(RGB LED on GUI) and adaptive to the environment - when environment is bright, smart light is supposed to be dark so that saving power. When environment is dark, smart light is designed to be bright so that offering light source.

The main components of the project is ambient light sensor, QT GUI programming and RGB LED light control circuit. In QT GUI , there are 3 knobs with 3 thermometer to indicate the LED colours and intensity. By dragging the specific knob, related colour intensity of LED could be modified immediately. Moreover, ambient light sensor opt3001 is chosen for retrieving environment light intensity as LUX and then send to QT GUI on raspberry pi as threshold. This adaptive threshold limit the maximum intensity to achieve the goal

_Wang Xiao_ is responsible for the PCB schematic design, PCB routing and fabrication. _Ruigang_ Chen is responsible for the ambient light sensor, QT GUI and LED control programming. The time is allocated more or less equally as hardware and software. PCB were prepared patiently to make sure programming properly and program in c++ is properly organised.

### **Overview** 

