# Arduino Sequential LED Blink

## 📖 Overview

This project demonstrates sequential LED blinking using an Arduino Uno. Three LEDs blink one after another in a continuous loop with a fixed delay. It is a beginner-friendly Arduino project that helps in understanding digital outputs, LED interfacing, and basic programming.

---

## 🛠️ Components Used

- Arduino Uno
- Breadboard
- 3 LEDs (Red, Yellow, Green)
- 3 × 1 kΩ Resistors
- Jumper Wires
- USB Cable

---

## 🔌 Circuit Connections

| Arduino Pin | LED |
|--------------|-----|
| D13 | Red LED |
| D12 | Yellow LED |
| D11 | Green LED |
| GND | Common Ground |

---

## ⚙️ Working

1. The Arduino initializes all three LED pins as OUTPUT.
2. The Red LED turns ON for 400 ms and then turns OFF.
3. The Yellow LED turns ON for 400 ms and then turns OFF.
4. The Green LED turns ON for 400 ms and then turns OFF.
5. The sequence repeats continuously.

---

## 💻 Arduino Functions Used

- `pinMode()`
- `digitalWrite()`
- `delay()`

---

## 📸 Project Images

### Breadboard Circuit

![Breadboard Circuit](images/circuit.png)

### Circuit Schematic

![Circuit Schematic](images/circuit-schematic.png)

### Arduino Code

![Arduino Code](images/code.png)

---

## 🎥 Demo Video

The project demonstration video is available in the `video` folder.

---

## 📁 Project Structure

```
arduino-sequential-led-blink/
│
├── Arduino-Sequential-LED-blink.ino
├── README.md
├── images/
│   ├── circuit.png
│   ├── circuit-schematic.png
│   └── code.png
└── video/
    └── demo.mp4
```

---

## 📚 Learning Outcomes

- Arduino programming basics
- Digital output control
- LED interfacing
- Breadboard wiring
- Sequential execution using `delay()`

---

## 👨‍💻 Author

**Sovik Shekhar**

ECE (VLSI) Student