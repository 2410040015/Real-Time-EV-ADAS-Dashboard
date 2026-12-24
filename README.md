
Real-Time-EV-ADAS-Dashboard


⚡ EV ADAS Dashboard (STM32 + Python)


About the Project

An Electric Vehicle (EV) and Advanced Driver Assistance Systems (ADAS) monitoring dashboard built during my internship. Firmware written in STM32CubeIDE runs on a simulated STM32 Blue Pill board in PICSimLab, sending live sensor values over UART to a Python dashboard.

Hardware Simulation Setup (PICSimLab)

• Microcontroller: STM32 Blue Pill (STM32F103C8T6) programmed using STM32CubeIDE
• Potentiometers: Simulate Accelerator Pedal (ACC_P), Brake Pedal (BRK_P), Battery Charge (SOC), and Motor Temperature (M_TEMP)
• Ultrasonic Sensors (HC-SR04): Measure Front, Left, and Right obstacle distances for collision alerts and Blind Spot Detection (BSD)
• Outputs: Status LEDs (COL, BSD_L, BSD_R) and Virtual Terminal (VTerm) sending data via UART

Python Dashboard Features

• Speed & History: Live speedometer (km/h) and speed graph.
• Battery & Mode: Shows battery percentage (99.9%), estimated range (km), and driving mode (NORMAL).
• EV Metrics: Displays Motor Torque (Nm), Accelerator/Brake %, Motor Temperature (°C), Fault codes, and Alarm status (CRITICAL).
• ADAS Bird's-Eye View: Shows front vehicle distance (cm), Time-to-Collision (TTC), and left/right blind spot warnings.

Project Files, Presentation & Links

• Python Source Code: [dashboard.py] (click the file above to view the code)
• Presentation: [ppt for internship.pptx] (click the file above to view or download)
• Video Demonstration: Watch the Live Demo Video(https://drive.google.com/file/d/1SZb9wGT6XBTF7i_rMjAEULEtkluu34oC/view?usp=drive_link)
