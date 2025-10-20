# 👥 Visitor Counter System Using IR Sensors

This project demonstrates a **Visitor Counter System** that uses **Infrared (IR) sensors** and a **microcontroller (ATmega32)** to automatically count the number of people entering and exiting a room. The count is displayed in real-time on a **16x2 LCD display**.

---

## 🚀 Project Overview

The **Visitor Counter System** automatically tracks people entering and exiting a room using two IR sensors placed at the entrance.  
When someone crosses the first sensor before the second, the system counts an **entry**.  
If the second sensor is triggered before the first, it counts an **exit**.  
The updated number of visitors inside the room is displayed instantly on the LCD.

This system is simple, affordable, and ideal for **classrooms, offices, labs, and public places** where occupancy monitoring is important.

---

## 🎯 Features

- ✅ **Automatic & Contactless Counting** – No human intervention required  
- 📟 **Real-time Display** – Live visitor count shown on LCD  
- 🔄 **Direction Detection** – Entry and exit recognized using sensor sequence  
- ⚙️ **Low Power Consumption** – Operates efficiently on 5V  
- 💡 **Expandable** – Can include buzzer alerts for full-room detection  
- 🧠 **Educational Value** – Great for learning microcontrollers and sensors  

---

## 🧩 Components Used

| Component | Description |
|------------|-------------|
| **ATmega32** | 8-bit AVR microcontroller used for processing input/output logic |
| **16x2 LCD Display** | Displays visitor count in real time |
| **IR Sensor Modules (x2)** | Detect people entering and exiting |
| **Power Supply (5V or 9V)** | Powers the circuit |
| **Connecting Wires** | For interconnection between modules |
| **Breadboard / PCB** | For circuit assembly |

---

## ⚙️ Working Principle

1. **Entry Detection**  
   - Sensor 1 → Sensor 2 sequence  
   - Visitor count **increases by 1**

2. **Exit Detection**  
   - Sensor 2 → Sensor 1 sequence  
   - Visitor count **decreases by 1**

3. **LCD Display**  
   - Continuously updates the message:  
     ```
     Visitors: X
     ```

4. **Boundary Conditions**
   - Count cannot go below 0  
   - Optional max capacity alert (e.g., buzzer for >50 people)

---

## 🧠 Methodology

- Two IR sensors are placed at the entrance.
- The ATmega32 reads the sensor signals and determines movement direction.
- Based on the order of trigger:
  - Increment → Entry  
  - Decrement → Exit
- Count is displayed on a 16x2 LCD.
- Debouncing and delay logic are implemented to avoid false triggers.

---


