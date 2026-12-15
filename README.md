# 🫀 Impulse Band: Analog ECG Monitor

An analog ECG (electrocardiogram) monitor built on a custom PCB. The board picks up the heart's electrical signal through electrodes, amplifies and filters it, and an ESP32-C3 shows the waveform and heart rate (BPM) on a small display.

![Impulse Band](Images/Images/enclosure.jpeg)

## ⚙️ How it works
1. **Electrode input:** signals enter through a 3.5 mm audio jack (right arm, left arm, right leg).
2. **Instrumentation amplifier:** amplifies the tiny ECG signal while rejecting noise common to both electrodes. A right-leg drive circuit cancels more of that noise.
3. **Filters:** a 50 Hz notch, a high-pass (about 1.1 Hz) and a low-pass (about 69 Hz) remove mains hum and unwanted frequencies.
4. **ESP32-C3:** samples the conditioned signal at 250 Hz and works out the BPM.
5. **Display:** a 2.4 inch TFT shows the scrolling ECG trace and the BPM.

## 👥 Team
Team project by **Kovarththany Sokkanathan**, **Sanjuthan Y**, **Aboorvanatha A** and **Sapareesan S**.
University of Moratuwa, EN2091 Laboratory Practice and Project.

## 🙋 My contribution
- Designed the **PCB** (schematic and board layout)
- **Soldered and assembled** the board

## 📁 What's in this repository
- `schematic/`: circuit schematic
- `pcb/`: PCB layout 
- - `Enclosure/`: 3D view
- `images/`: photos of the board and test results
- `firmware/`: ESP32 code

## 📊 Status
Working prototype. The ECG trace and BPM show on the display. Rev V1 of the PCB has a few known issues:
