<div align="center">

# SAVONIA UNIVERSITY OF APPLIED SCIENCES

### Degree Programme in Internet of Things

<br>

## Gesture Recognition and Training Using an AI Model

### Sensing, deciding and acting on an ESP32-S3 with an MPU-6050 and Edge Impulse

<br>

**Course:** Embedded Programming 2
**Report type:** Course project report

<br>

| | |
|---|---|
| **Authors** | Leslie Foncham and Daba Jepthtan |
| **Group** | IT24SP |
| **Teacher** | Johannes Geisler |
| **Date** | December 2026 |
| **Place** | Kuopio |

</div>

---

## Abstract

| | |
|---|---|
| **Authors** | Leslie Foncham and Daba Jepthtan |
| **Title** | Gesture Recognition and Training Using an AI Model |
| **Course** | Embedded Programming 2 |
| **Pages** | 18 (including appendices) |
| **Date** | December 2026 |

The aim of this project was to build a small embedded system that recognises hand gestures and reacts to them. The idea follows a simple chain: **sense → decide → act**. An MPU-6050 motion sensor, connected to an ESP32-S3 development board, measures acceleration in three axes. A neural network, trained with the Edge Impulse platform, decides which gesture is being made. The board then shows the result with LEDs: blue for *wave*, red for *up-down*, green for *circle*, and all LEDs off when there is no gesture (*idle*).

The work was done in three stages: data collection, model training and deployment. Data was recorded at 50 Hz through a custom Arduino sketch. The Edge Impulse data forwarder could not authenticate in our setup, so we wrote a Python recording tool that saves each ten-second recording as a labelled CSV file. In total, about four minutes of training data were collected and turned into 582 windows of two seconds each. A spectral-analysis feature block (39 features) and a small dense neural network (20 + 10 neurons) were trained for 30 cycles.

The quantised (int8) model reached **74.4 % validation accuracy**, with a weighted F1 score of 0.72. *Idle* was recognised perfectly and *up-down* and *wave* very well, but *circle* was often confused with *wave*. The model is very light: about **1 ms inference time, 1.4 kB of RAM and 15.2 kB of flash**, so it fits easily on the ESP32-S3. The main lessons were how much data quality and clean labelling matter, and how to solve practical problems with serial ports, USB settings and libraries. The report ends with concrete steps to push the accuracy above 90 %.

**Keywords:** embedded systems, TinyML, gesture recognition, ESP32-S3, MPU-6050, Edge Impulse, neural network

---

## Contents

1. [Introduction](#1-introduction)
2. [Background](#2-background)
3. [System design](#3-system-design)
4. [Implementation](#4-implementation)
5. [Results](#5-results)
6. [Discussion](#6-discussion)
7. [Conclusions](#7-conclusions)
8. [References](#references)
9. [Appendices](#appendices)

---

## 1 Introduction

Most of us move our hands to communicate without thinking about it. Teaching a small microcontroller to understand those movements is a nice example of how artificial intelligence is moving from big servers into tiny devices. This field is often called *TinyML*: machine learning models that run directly on microcontrollers, without a network connection and with very little power.

In this project for the *Embedded Programming 2* course, we built a gesture-recognition device from scratch. The goal was not only to train a model, but to build the whole chain from a physical movement to a visible reaction:

> **Sense** – the MPU-6050 measures how the hand moves.
> **Decide** – a neural network classifies the movement.
> **Act** – the board lights an LED with a colour that matches the gesture.

### 1.1 Objectives

The project had four concrete objectives:

1. Connect an MPU-6050 accelerometer to an ESP32-S3 and read reliable data at a fixed sample rate.
2. Collect a labelled dataset of four classes: **wave**, **updown**, **circle** and **idle**.
3. Train and evaluate a classification model in Edge Impulse.
4. Deploy the model to the board so that it controls the LEDs in real time.

| Gesture | Description | LED output |
|---|---|---|
| 👋 **wave** | Hand moves side to side | 🔵 Blue (on-board RGB) / yellow LED |
| ↕️ **updown** | Hand moves up and down | 🔴 Red |
| ⭕ **circle** | Hand draws circles in the air | 🟢 Green |
| ✋ **idle** | No gesture, the board is still | ⚫ Off |

*Table 1. Gestures and the reaction of the board.*

### 1.2 Scope

The project focuses on accelerometer data only (three axes). The gyroscope of the MPU-6050 is not used in the model. The work covers the full pipeline, but the main evaluation is based on the validation results from Edge Impulse.

---

## 2 Background

### 2.1 Accelerometers and the MPU-6050

The **MPU-6050** is a widely used six-axis motion sensor. It has a three-axis accelerometer and a three-axis gyroscope, and it communicates over the I²C bus (InvenSense 2013). An accelerometer measures acceleration along the X, Y and Z axes. When the sensor is still, it measures only gravity, about 9.81 m/s². When the hand moves, the values change in patterns that are typical for each gesture.

Our data shows this clearly. In an *idle* recording, the values barely move (standard deviation about 0.01–0.02 m/s²). In a *circle* recording, the values swing by several m/s² on all axes (Table 2).

| Recording | accX mean / std | accY mean / std | accZ mean / std |
|---|---|---|---|
| idle.01 | 1.29 / **0.02** | −0.24 / **0.01** | 8.44 / **0.01** |
| circle.01 | −7.56 / 1.48 | 0.54 / 0.92 | 3.53 / 2.15 |
| circle.02 | −8.37 / 1.89 | 1.68 / 1.34 | 0.56 / 2.99 |
| circle.03 | −8.08 / 3.09 | 0.81 / 1.12 | 1.55 / 3.85 |
| circle.04 | −4.27 / 2.72 | 0.45 / 1.71 | 6.33 / 1.86 |

*Table 2. Mean and standard deviation (m/s²) of five recorded samples, 500 readings each.*

### 2.2 TinyML and Edge Impulse

**Edge Impulse** is a web-based platform for building machine-learning models for embedded devices (Edge Impulse 2024). It guides the developer through a fixed workflow:

1. **Data acquisition**: upload or record labelled sensor data.
2. **Impulse design**: choose a window size, a signal-processing block and a learning block.
3. **Training**: train a neural network and check its accuracy.
4. **Deployment**: export the model, for example as an Arduino library.

The exported library includes the signal processing and the model itself, optimised with the **EON™ Compiler** and quantised to 8-bit integers, so it runs fast on small hardware.

### 2.3 Spectral analysis

Raw acceleration values are hard for a small network to learn from directly. The **spectral analysis** block first filters the signal and then calculates features such as the RMS value, the frequency peaks and the spectral power of each axis. A gesture like *wave* repeats at a typical rhythm, which shows up as a clear peak in the frequency domain. With three axes, this block produced **39 features** per window in our project.

---

## 3 System design

### 3.1 Hardware

| Component | Model | Purpose |
|---|---|---|
| Microcontroller | **ESP32-S3-DevKitC-1** (Arduino: *ESP32S3 Dev Module*) | Reads the sensor, runs the model, controls the LEDs |
| Motion sensor | **MPU-6050** on a STEMMA QT cable | Measures acceleration (±8 g range) |
| Output | On-board RGB LED (GPIO 38) | Shows the detected gesture in colour |
| Output (optional) | Green, yellow and red LEDs with 220 Ω resistors | Extra visual feedback on the breadboard |
| Connection | USB-C cable to the board's **UART** port | Power, programming and serial data |

*Table 3. Hardware components.*

The STEMMA QT cable makes the sensor wiring simple: black = GND, red = 3.3 V, blue = SDA, yellow = SCL. Because the I²C pins can differ between setups, the firmware **searches for the sensor automatically** on the possible pin pairs at start-up (default SDA 8 / SCL 9).

### 3.2 System overview

```
 ┌──────────────┐  I²C   ┌───────────────────────────────────────┐        ┌──────────────┐
 │   MPU-6050   │ ─────▶ │              ESP32-S3                 │ ─────▶ │   RGB LED    │
 │ accelerometer│        │  SENSE: read accX, accY, accZ @ 50 Hz │        │ blue / red / │
 └──────────────┘        │  DECIDE: Edge Impulse model (2 s)     │        │ green / off  │
       hand              │  ACT:    set LED colour               │        └──────────────┘
     movement            └───────────────────────────────────────┘
                                        │ USB serial (data collection only)
                                        ▼
                          ┌──────────────────────────────┐        ┌──────────────────┐
                          │  PC: record_gestures.py      │ ─────▶ │  Edge Impulse    │
                          │  → labelled CSV files        │ upload │  (train model)   │
                          └──────────────────────────────┘        └──────────────────┘
```

*Figure A. The data flow during data collection (bottom) and during normal operation (top).*

### 3.3 Software

| Part | Language / tool | Role |
|---|---|---|
| `gesture_collect.ino` | Arduino C++ | Streams `accX,accY,accZ` at 50 Hz over serial |
| `record_gestures.py` | Python 3 + pyserial | Records 10-second labelled samples into CSV files |
| Edge Impulse Studio | Web platform | Feature extraction, training, evaluation |
| `gesture_led.ino` | Arduino C++ + Edge Impulse library | Runs the model and controls the LEDs |

*Table 4. Software components.*

---

## 4 Implementation

### 4.1 Step 1: Reading the sensor

The first sketch, `gesture_collect.ino`, initialises the MPU-6050 with the Adafruit MPU6050 library and configures it exactly as the final application uses it:

- **Accelerometer range:** ±8 g
- **Digital low-pass filter:** 21 Hz
- **Sample rate:** 50 Hz (one reading every 20 ms, timed with `micros()`)

Each sample is printed as one line, for example `1.257,-0.235,8.452`. Only numbers are sent over the serial line, so the status is shown with the LED instead: a short green blink every second means "sensor OK, data is flowing", and a white blink means "sensor not found".

Using the same settings during data collection and during inference is important. If the model is trained on data from one configuration and then sees data from another, the accuracy drops.

### 4.2 Step 2: Collecting the data

Our first plan was to use the **Edge Impulse data forwarder**, a command-line tool that sends serial data straight to the Edge Impulse project. The board side worked well: the tool detected the correct frequency (50 Hz) and three axes. However, the connection to the Edge Impulse server failed repeatedly with *"Failed to authenticate … Failed to parse message"*, even with a fresh API key.

Instead of getting stuck, we wrote our own recording tool in Python, `record_gestures.py`. It:

- opens the board's COM port,
- shows a 3-2-1 countdown, then records exactly **500 samples (10 s)**,
- saves the result as `label.NN.csv` with a `timestamp,accX,accY,accZ` header,
- lets the user switch between gestures with the keys 1–4,
- reconnects automatically if the USB connection drops during a recording.

Because Edge Impulse reads the label from the part of the file name before the first dot, files such as `wave.03.csv` were labelled automatically when they were uploaded.

### 4.3 Step 3: Impulse design

In Edge Impulse, an *impulse* was created with the following settings:

| Setting | Value |
|---|---|
| Input axes | accX, accY, accZ |
| Window size | 2000 ms (100 samples) |
| Frequency | 50 Hz |
| Processing block | Spectral analysis (scale axes = 1, decimation = 1, low-pass filter) |
| Learning block | Classification (neural network) |

*Table 5. Impulse configuration.*

Figure 1 shows one *updown* sample. The light-blue line (accZ) rises and falls regularly, which is exactly the pattern we expected for an up-and-down movement. The window on the left shows the two-second part that the model sees at a time.

![Figure 1. Raw data of the sample updown.06 and the filtered signal of one window](images/fig1_raw_data_spectral.png)

*Figure 1. Raw data and filtered DSP result of the sample `updown.06`.*

### 4.4 Step 4: Feature generation

When the features were generated, Edge Impulse created **582 windows** from 37 files, about **4 minutes 4 seconds** of data (Figure 2):

| Class | Windows |
|---|---|
| wave | 205 |
| updown | 164 |
| circle | 123 |
| idle | 82 |
| unknown | 8 |
| **Total** | **582** |

*Table 6. Number of training windows per class.*

The feature calculation takes about **11 ms** and **2 kB of RAM** on the target device.

![Figure 2. Output of the feature generation](images/fig2_feature_generation.png)

*Figure 2. Feature generation output and on-device performance of the DSP block.*

The **feature explorer** (Figure 3) is a useful way to check the data before training. Each dot is one window, and windows that look alike end up close together. *Idle* forms its own tight cluster, far from the other gestures. *Wave* and *updown* each form their own groups. *Circle* (dark blue) is spread over several places and partly overlaps with *wave* and *updown*. This already hinted that *circle* would be the hardest class.

![Figure 3. Feature explorer](images/fig3_feature_explorer.png)

*Figure 3. Feature explorer: each dot is one two-second window.*

### 4.5 Step 5: Training the neural network

The classifier was trained with the default Edge Impulse architecture:

| Parameter | Value |
|---|---|
| Input layer | 39 features |
| Hidden layer 1 | Dense, 20 neurons |
| Hidden layer 2 | Dense, 10 neurons |
| Output layer | 10 classes (see Section 6.1) |
| Training cycles (epochs) | 30 |
| Learning rate | 0.0005 |
| Processor | CPU |

*Table 7. Neural network settings.*

![Figure 4. Neural network settings](images/fig4_nn_settings.png)

*Figure 4. Training settings in Edge Impulse.*

Training finished successfully ("Job completed (success)"). The model was then automatically quantised to 8-bit integers for the microcontroller.

![Figure 5. Training output](images/fig5_training_complete.png)

*Figure 5. Training output showing a successful training job.*

### 4.6 Step 6: Deployment

For deployment, the model is exported as an **Arduino library** (Deployment → Arduino library → Build) and added in the Arduino IDE with *Sketch → Include Library → Add .ZIP Library*. The application sketch, `gesture_led.ino`, then:

1. keeps a **sliding window** of the latest two seconds of data,
2. runs the classifier every 0.2 s (every 10 new samples),
3. accepts a result only if the confidence is **at least 70 %** and the same answer comes **twice in a row**,
4. sets the LED colour for the winning class, or turns the LED off for *idle* or an uncertain result.

Steps 3 and 4 make the output calm and reliable. Without them, the LED flickers between colours during the short moments when the movement changes.

---

## 5 Results

### 5.1 Accuracy

The quantised (int8) model reached the following results on the validation set:

<div align="center">

| Metric | Value |
|:---:|:---:|
| **Accuracy** | **74.4 %** |
| Loss | 0.74 |
| Weighted precision | 0.79 |
| Weighted recall | 0.74 |
| Weighted F1 score | 0.72 |

</div>

*Table 8. Validation metrics.*

![Figure 6. Accuracy and confusion matrix](images/fig6_accuracy_confusion.png)

*Figure 6. Validation accuracy and confusion matrix.*

### 5.2 Confusion matrix

The confusion matrix (Figure 6) shows where the model succeeds and where it makes mistakes:

| True class | Correct | Main confusion |
|---|---|---|
| **idle** | **100 %** | – |
| **updown** | high (green cell) | small part as *wave* |
| **wave** | high | 15.7 % as *idle* |
| **circle** | **27.3 %** | **68.2 % as *wave***, 4.5 % as *updown* |
| unknown | 0 % | 100 % as *idle* |

*Table 9. Summary of the confusion matrix.*

The data explorer (Figure 7) confirms this: most of the red, "incorrect" dots belong to *circle*.

![Figure 7. Metrics and data explorer](images/fig7_metrics.png)

*Figure 7. Weighted metrics and the classified samples in the data explorer.*

### 5.3 On-device performance

<div align="center">

| Inference time | Peak RAM | Flash |
|:---:|:---:|:---:|
| **1 ms** | **1.4 kB** | **15.2 kB** |

</div>

*Table 10. Estimated on-device performance of the model (EON™ Compiler).*

![Figure 8. On-device performance](images/fig8_on_device.png)

*Figure 8. On-device performance estimate.*

These numbers were estimated for the default target, an Arm Cortex-M4F at 80 MHz. The ESP32-S3 runs at 240 MHz and has 512 kB of RAM, so the model uses only a tiny part of its resources. Together with the DSP block (11 ms), one classification takes well under 20 ms, which is far below the 200 ms between two classifications.

---

## 6 Discussion

### 6.1 Why does *circle* get confused with *wave*?

The most interesting result is the weak recognition of *circle*. When we looked more closely, we found three likely reasons:

1. **The sensor was held at different angles.** The average of accZ in the four circle recordings ranges from **0.56 to 6.33 m/s²** (Table 2). This means the board was tilted differently each time. For the model, this looks like four different gestures.
2. **A circle contains a wave.** A circle drawn in the air is basically a side-to-side movement combined with an up-and-down movement. With only accelerometer data, part of the circle looks exactly like *wave*.
3. **Less data.** *Circle* had 123 windows, against 205 for *wave*.

### 6.2 Labelling problems

The training set shows **10 classes** instead of the expected 4: `0`, `235`, `501`, `718`, `circle`, `idle`, `shake`, `unknown`, `updown` and `wave`. The numeric labels and `shake` come from earlier test uploads with a different file name or CSV format. They contain no windows, but they still make the output layer bigger. The few `unknown` samples were all classified as *idle*, which actually makes sense, because they were probably recorded while the board was not moving. Cleaning these labels is the easiest improvement.

### 6.3 Practical challenges and how we solved them

A large part of the project was solving real-world problems that are not visible in the final result, but taught us a lot:

| Problem | Cause | Solution |
|---|---|---|
| `fatal error: gestures_record.ino: No such file` | An `.ino` sketch cannot be included like a library | Include the Edge Impulse header `<project>_inferencing.h` |
| No numbers in the Serial Monitor, only boot text | *USB CDC On Boot* did not match the USB port in use | UART port → *USB CDC On Boot: Disabled* |
| `Could not open COM14 … Access is denied` | Arduino IDE and data forwarder tried to use the same port | Only one program uses the port at a time |
| Data forwarder: *Failed to authenticate* | Communication problem between the CLI and the server | Our own Python recorder + CSV upload |
| `ClearCommError failed` during recording | USB connection dropped while moving the board | Automatic reconnection in the script, cable fixed in place |
| `Core dump data check failed` at start-up | Empty core dump partition | Harmless, no action needed |

*Table 11. Problems encountered and their solutions.*

The most valuable lesson was that **an embedded AI project is mostly about data and tooling**. Training the model took only a few minutes. Getting clean, consistent data from the sensor to the platform took most of the time.

### 6.4 Suggestions for improvement

To push the accuracy above 90 %, we would do the following:

1. **Delete the extra labels** (`0`, `235`, `501`, `718`, `shake`, `unknown`) so the model has exactly four outputs.
2. **Record more *circle* data** (at least 3 minutes), always holding the board in the same orientation.
3. **Add the gyroscope** (gx, gy, gz). Rotation data separates a circle from a wave much better than acceleration alone.
4. **Balance the classes** so that each class has a similar number of windows.
5. **Train longer** (e.g. 100 cycles) and try the *Autotune parameters* button in the spectral block.
6. **Set the target device** to the ESP32-S3 in Edge Impulse for more accurate performance estimates.
7. **Test on the device** with new people and new recordings to measure real-world accuracy, not only validation accuracy.

---

## 7 Conclusions

In this project we built a complete gesture-recognition system on an ESP32-S3 that **senses** movement with an MPU-6050, **decides** with a neural network trained in Edge Impulse, and **acts** by lighting an LED in a different colour for each gesture.

The model reached **74.4 % validation accuracy** and runs in about **1 ms using 1.4 kB of RAM**, which shows that machine learning is very realistic even on small, low-cost hardware. *Idle*, *updown* and *wave* were recognised well. *Circle* needs more and more consistent data, and probably gyroscope data, to be recognised reliably.

Beyond the numbers, the project gave us practical experience with the whole TinyML workflow: sensor configuration, serial communication, writing our own data tools when the standard tools failed, training and evaluating a model, and deploying it to a microcontroller. With the improvements listed in Section 6.4, we are confident the system can become accurate enough for real use, for example as a touch-free controller for lights or presentations.

---

## References

Adafruit Industries. 2024. *Adafruit MPU6050 Arduino library*. GitHub. https://github.com/adafruit/Adafruit_MPU6050

Edge Impulse. 2024. *Edge Impulse documentation*. https://docs.edgeimpulse.com

Espressif Systems. 2024. *ESP32-S3-DevKitC-1 user guide*. https://docs.espressif.com

Espressif Systems. 2024. *Arduino core for the ESP32*. GitHub. https://github.com/espressif/arduino-esp32

InvenSense. 2013. *MPU-6000 and MPU-6050 product specification, revision 3.4*. InvenSense Inc.

Warden, P. & Situnayake, D. 2019. *TinyML: Machine learning with TensorFlow Lite on Arduino and ultra-low-power microcontrollers*. Sebastopol: O'Reilly Media.

---

## Appendices

### Appendix 1. Source files

| File | Description |
|---|---|
| `gesture_collect.ino` | Data-collection firmware (50 Hz, ±8 g, 21 Hz filter) |
| `record_gestures.py` | Python tool that records labelled 10-second CSV samples |
| `gesture_led.ino` | Final application: Edge Impulse model + LED output |

### Appendix 2. Example of a recorded CSV file

```
timestamp,accX,accY,accZ
0,1.257,-0.235,8.452
20,1.257,-0.227,8.444
40,1.262,-0.213,8.43
...
9980,1.329,-0.256,8.44
```

*Beginning of `idle.01.csv` (500 rows, one every 20 ms).*

### Appendix 3. Decision logic in `gesture_led.ino`

```cpp
// not confident enough -> treat it as "no gesture"
String answer = (best_val >= CONFIDENCE) ? best_label : String("idle");

// only switch after the same answer CONFIRM_RESULTS times in a row
if (answer == candidate) candidate_count++;
else { candidate = answer; candidate_count = 1; }

if (candidate_count >= CONFIRM_RESULTS) show_gesture(candidate);
```

### Appendix 4. Recording procedure

1. Upload `gesture_collect.ino` and close the Arduino IDE.
2. Run `python record_gestures.py COM14`.
3. Press Enter, wait for the countdown, perform the gesture for 10 seconds.
4. Repeat 12–18 times per gesture, switching gestures with keys 1–4.
5. Upload all files to Edge Impulse with *Label: infer from filename*.
