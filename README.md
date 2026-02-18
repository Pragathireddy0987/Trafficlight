This project demonstrates how to control multiple LEDs in a sequence to simulate a traffic signal system.

The traffic light sequence works as follows:

🟢 Green ON (10 seconds)

🟡 Amber ON (1 second)

🔴 Red ON (10 seconds)

🟡 Amber ON (1 second)

Repeat continuously

This is a beginner-friendly embedded systems project using Python.

🛠 Hardware Requirements

🖥 Raspberry Pi

🔴 Red LED

🟡 Amber (Yellow) LED

🟢 Green LED

🔌 3 Resistors (220Ω recommended)

🔗 Jumper wires

🍞 Breadboard (optional)

🔌 GPIO Pin Configuration
LED Color	GPIO Pin
Green	GPIO 2
Amber	GPIO 3
Red	GPIO 4
💻 Software Requirements

Python 3

gpiozero library

Install gpiozero if needed:

pip install gpiozero

▶️ How to Run

Connect LEDs according to the GPIO configuration.

Save the file as Trafficlight.py

Run the program:

python Trafficlight.py


The traffic light sequence will start automatically and repeat continuously.

📂 Project Structure
Trafficlight.py
README.md
