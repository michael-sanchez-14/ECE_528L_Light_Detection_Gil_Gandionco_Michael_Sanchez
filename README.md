# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Light Detection (I2C)
The Light Detection (I2C) lab interfaces with the following:
* Pololu Gearmotor with Encoder - [Product Link](https://www.pololu.com/product/3675)
* OPT3001 Ambient Light Sensor - TI BP-BASSENSORSMKII BoosterPack - [Product Link](https://www.ti.com/tool/BP-BASSENSORSMKII)

## Overview
This Lab introduces the implementation of the I2C communication protocol. I2C is also known as Inter-Intergrated Circuit which is a two wire communication protocol. The lab involves interfacing the OPT3001 Ambient Light sensor through the eUSCI-B1 module. The sensor is used to measure the ambient light intensity in lux and transmits the data to the robot using I2C. The objective of the lab is to control the speed of the robot based on the light intensity using data retrieved from the sensor.

## Components Used:
For this lab we used the following components:
* User LEDs of the TI MSP432 LaunchPad
* Pololu Gearmotor with Encoder - [Product Link](https://www.pololu.com/product/3675)
* MSP432 LaunchPad
* USB-A to Micro-USB cable
* TI-RSLK MAX Chassis 
* Oscilloscope Probes
* OPT3001 Ambient Light Sensor - TI BP-BASSENSORSMKII BoosterPack - [Product Link](https://www.ti.com/tool/BP-BASSENSORSMKII)

## Pre Lab
1. What is lux? What formula is used to calculate the lux measured by the OPT3001 Ambient Light Sensor? Refer to the OPT3001 Datasheet in the Result Register section (7.6.1.1.1).

Lux is the unit of illuminance. The formula the OPT3001 uses to calculate:
lux = LSB_Size × R[11:0], where LSB_Size = 0.01 × 2<sup>E[3:0]</sup>

2. What possible I2C addresses can be used by the OPT3001 Ambient Light Sensor? In a table, list the addresses in hexadecimal format and provide each pin connection. Refer to the OPT3001 Datasheet in the Serial Bus Address section (7.3.4.1).

| Device I2C | ADDR Pin |
| :---: | :---: |
| 0x44 | GND |
| 0x45 | VDD |
| 0x46 | SDA |
| 0x47 | SCL |

3. What is a struct in C? What can it be used for? Provide an example of using a struct by writing a short program that defines a struct with two int members. Initialize the members of the struct with any values of your choice and print their values.

A struct in C is a user defined data type, it is used to group different variables. [program](examplestruct.c)

## Post Lab
1. What would happen to the shape of the SCL and SDA signals if the values of the pull-up resistors were significantly increased?

If the values of the pull-up resistors were significantly increased, it would cause the the rising edge of the signal to gradually increase instead of going from low to high immediately. The effects can be seen in the images in the Analysis and Results section of the README.

2. How can multiple peripheral devices use the same I2C bus? How does the main I2C controller know when to transmit or receive data from the peripheral device?

Multiple peripheral devices can use the same I2C bus because each peripheral has its own address. The main I2C device starts communicating with the other peripherals and transmits the 7-bit address of the intended peripheral. All peripherals are monitoring the bus but only the peripheral with the matching address sends an acknowledge signal and participates in the transaction.

3. What are some advantages and disadvantages of using I2C? List at least three reasons for each.
Advantages:
* Less wires needed to physically connect two devices
* Supports communication between multiple master and multiple slave devices
* Device specific address means that it makes it easier to connect multiple devices, we can just add on another device and that device is only communicating if its address is received

Disadvantages:
* Half duplex, meaning it can only take in one direction of data 
* An error in the wiring can cause the other slave devices to not get data when it should
* Slower compared to other communication protocols like SPI

4. Based on your results from the Procedure section, what was your measured SCL clock frequency? Is this value higher or lower than the expected SCL frequency? If there is a discrepancy between the measured and expected clock frequency values, explain why.

The measure SCL clock frequency was 68.18 kHz while the expected is 400 kHz. The results did not display a clean square wave as seen by the rounded edges and irregular peaks. The discrepancy could have been resulted from faulty probe and oscilloscope sampling limitations.

## Analysis and Results:
The start of the lab required a function that would initialize the I2C communication using the EUSCI_B1 module. After initializing, several different functions were implemented that utilize the I2C communciation. The functions are:
* EUSCI_B1_I2C_Send_A_Byte 
* EUSCI_B1_I2C_Send_Multiple_Bytes
* EUSCI_B1_I2C_Receive_A_Byte
* EUSCI_B1_I2C_Receive_Multiple_Bytes

Next was modifying OPT3001.c source file and completing the functions for the sensor:
* OPT3001_Write_Data
* OPT3001_Read_Data
* OPT3001_Write_Register
* OPT3001_Write_Configuration
* OPT3001_Init

The lab consist of configuring the main.c source file to include the neccessary header files, define statements, and global variables. The main function was updated to initalize several different functions such as the Motor_Init(), EUSCI_B1_I2C_Init(), and OPT3001_Init(). Several functions were implemented like Controller_1(), Timer_A1_Periodic_Task() and Sample_Light_Sensor(). The Controller_1() function controlled the behavior of the robot by making it move forward if the lux value was greater than or equal to the threshold value. The Timer_A1_Periodic_Task() was used to periodically call Controller_1(). Sample_Light_Sensor() calculated the lux value. The main function printed out the data from the light sensor into the serial terminal. The lab involved using an oscilloscope to see the data from the SDA and SCL. The images from the oscilloscope are:

* [image1](ece528L_i2c_transaction.jpg)
* [image2](ece528L_opt3001_i2c_address.jpg)

Lastly, the lab required to change the Controller_1() function to include the following requirements:
* The speed of the motors should gradually increase as the measured light intesnity increases
* The duty cycle for the motors should never be above 70%
* If the lux value is too low, then the motors should stop running

The recorded video of the task working successfully is seen in [video](ece528L_task_video.mp4).

## Known Issues or Limitations
No known issues or limitations.

## Author Contribution
* Michael Sanchez
    * Worked on the odd numbered Pre and Post lab questions
    * Worked on the procedure 
* Gil Gandionco 
    * Worked on the even numbered Pre and Post lab questions.
    * Worked on the task
## References

* MSP432P4xx SimpleLink™ Microcontrollers
Technical Reference Manual
* [OPT3001 Ambient Light Sensor (ALS) datasheet](https://www.ti.com/lit/ds/symlink/opt3001.pdf?ts=1795059983792)
* [EmbeddedInterviewLab](https://embeddedinterviewlab.com/questions/what-are-the-advantages-and-disadvantages-of-i2c/)
* [TotalPhase](https://www.totalphase.com/blog/2016/08/advantages-limitations-i2c-communication/?srsltid=AY6E962cxMUXmXl7z55fM4od1YrxWYLTuslnrkpiIEGi7yGYAQrWqcSg)