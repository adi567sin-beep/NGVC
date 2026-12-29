This project implements the digital control domain (Zone 1) of a closed-loop Galvanic Vestibular Stimulation (GVS) research prototype using ESP32. It continuously monitors head orientation and postural deviations using an inertial measurement unit (IMU), processes sensor data through a complementary filter, and generates adaptive control signals based on detected deviations.

Key Features
- Real-time pitch and roll estimation.
- Accelerometer and gyroscope sensor fusion.
- Automatic gyroscope bias calibration.
- Adaptive PWM-based control.
- Real-time OLED visualization.
- CSV-based SD card data logging.
- Serial monitoring and manual control.
- Sensor fault detection and software failsafe mechanisms.
- Optoisolator interface for separation of digital and analog domains.
Technology Stack: Embedded C++, Arduino IDE, ESP32, MPU6050/MPU6500, SSD1306 OLED, SPI, I2C and PWM.

Project Status: Research and development — bench-testing prototype. Not validated for human or clinical use.
