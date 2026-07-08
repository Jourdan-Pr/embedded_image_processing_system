# Embedded Image Processing System

Qt • OpenCV • Embedded Linux • FPGA • UDP Networking

> A hardware/software integrated image processing platform that enables a desktop Qt application to communicate with an embedded Linux FPGA development board over UDP for real-time image processing and display.

---

## Overview

The Embedded Image Processing System is a hardware/software integrated application that allows a desktop Qt interface to remotely control real-time image processing performed on a Terasic VEEK-MT2S FPGA development board.

The VEEK-MT2S continuously captures a live video stream from its onboard camera. Through a custom Qt application, users can upload an overlay image, enable or disable overlay processing, and dynamically adjust brightness and contrast settings. These commands are transmitted over UDP to an embedded Linux application running on the board, where OpenCV processes each video frame before displaying the modified output on the LCD.

The project demonstrates desktop application development, embedded Linux programming, real-time computer vision, networking, and hardware/software integration within a single system.

---

## Objectives

- Develop a desktop application for remotely controlling an embedded vision system
- Capture a live video stream from the VEEK-MT2S onboard camera
- Allow users to upload an image for optional overlay onto the live camera feed
- Implement real-time brightness and contrast adjustment
- Transmit user commands between the PC and embedded hardware using UDP
- Process live video frames using OpenCV
- Display processed output on the FPGA-connected LCD
- Optimize processing performance for smooth real-time operation

---

## Key Features

- Live camera feed from the VEEK-MT2S
- Optional image overlay
- Real-time brightness adjustment
- Real-time contrast adjustment
- UDP-based communication
- Qt desktop interface
- Embedded Linux application
- OpenCV image processing
- Hardware/software integration
- Performance optimization

---

## System Architecture

```
              Desktop Computer
        ┌──────────────────────────┐
        │        Qt GUI            │
        │ Upload Overlay Image     │
        │ Brightness Control       │
        │ Contrast Control         │
        │ Overlay Toggle           │
        └────────────┬─────────────┘
                     │
              UDP Communication
                     │
                     ▼
        ┌──────────────────────────┐
        │ Embedded Linux Receiver  │
        │      Python + OpenCV     │
        └────────────┬─────────────┘
                     │
      Live Camera → Frame Processing
                     │
      Overlay • Brightness • Contrast
                     │
                     ▼
        ┌──────────────────────────┐
        │ Terasic VEEK-MT2S Board  │
        │       LCD Display        │
        └──────────────────────────┘
```

---

## Hardware

- Terasic VEEK-MT2S FPGA Development Board
- Embedded Linux
- LCD Display

---

## Software

| Category | Technologies |
|-----------|--------------|
| Programming Languages | C++, Python |
| GUI Framework | Qt |
| Image Processing | OpenCV |
| Networking | UDP |
| Operating System | Embedded Linux |
| Development Tools | Qt Creator |

---

## Image Processing Pipeline

1. The onboard camera continuously captures live video.
2. The Qt application allows the user to:
   - Upload an overlay image
   - Enable or disable the overlay
   - Adjust brightness
   - Adjust contrast
3. User commands and overlay images are transmitted to the embedded system over UDP.
4. The embedded Linux application receives the data.
5. OpenCV processes each frame of the live video stream by:
   - Applying brightness adjustments
   - Applying contrast adjustments
   - Overlaying the selected image (when enabled)
6. The processed video stream is displayed on the FPGA-connected LCD in real time.
---

## Results

The completed system successfully demonstrated:

- Reliable UDP image transmission
- Real-time hardware/software communication
- Interactive brightness and contrast adjustment
- Image overlay functionality
- Embedded OpenCV image processing
- Improved processing performance through software optimization

Performance optimization resulted in approximately:

- **27.6% reduction in image processing time**
- **4 FPS increase** in display performance

---

## Challenges

Several engineering challenges were encountered during development, including:

- Python 2.7 compatibility
- UDP packet reconstruction
- Image synchronization
- Hardware/software communication
- OpenCV optimization
- Embedded Linux debugging
- Display synchronization

These issues required extensive debugging and iterative testing before achieving reliable operation.

---

## Lessons Learned

This project strengthened my experience in:

- Hardware/software integration
- Embedded Linux development
- UDP networking
- Computer vision using OpenCV
- Real-time control interface development with Qt
- Embedded system debugging
- Performance optimization
- Engineering design and validation

---

## Future Improvements

Potential enhancements include:

- TCP support for reliable transmission
- JPEG compression before transmission
- Multi-threaded image processing
- GPU acceleration
- Real-time video streaming
- Additional image filters
- Edge detection
- Object detection
- Histogram equalization

---

## Repository Structure

```
embedded-image-processing-system/

README.md

docs/
    Final_Report.pdf

images/
    gui.png
    architecture.png

software/
    qt/
        qt_image_processor.cpp

    embedded/
        udp_receiver.py

results/

videos/
```

---

## Author

**Jourdan Proffit**

Bachelor of Science — Computer Engineering

Old Dominion University

---
