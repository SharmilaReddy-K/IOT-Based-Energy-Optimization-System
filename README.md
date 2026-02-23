**IoT-Based Smart Energy Optimization System
Overview**

This project presents an IoT-based energy optimization system for homes. It enables automatic meter readings, bill generation, and appliance monitoring, improving energy transparency and efficiency.

**Features**

Automatic energy meter readings and bill generation

Real-time monitoring of home appliances

Fire safety using an infrared flame sensor and buzzer alerts

Temperature and humidity monitoring

Remote control of appliances via IoT platform

**Components**

Microcontroller: PIC16F877A

Sensors: Voltage, Current, Temperature, Flame

Display: 16×2 LCD

Relay Module: 4-channel for appliance control

Buzzer: For safety alerts

Connectivity: ESP8266 Wi-Fi module

Cloud: ThingSpeak for real-time data storage and visualization

**How It Works**

Voltage and current sensors measure power consumption.

Data is processed by the PIC16F877A microcontroller.

Readings, units, and cost are displayed on the LCD.

Temperature, humidity, and flame detection trigger buzzer alerts for safety.

Appliance control commands are sent via IoT webpage.

All sensor data is sent to ThingSpeak through ESP8266 for real-time monitoring.

**Benefits**

Eliminates manual meter reading and billing

Reduces errors and energy-related corruption

Provides transparency and real-time insights

Enhances safety with buzzer alerts
