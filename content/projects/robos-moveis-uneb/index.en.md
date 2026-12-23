---
title: "Mobile robots for UNEB"
translationKey: "robos-moveis-uneb"
date: 2023-03-06
apenasAno: true
description: "Autonomous soccer robots and a technical course for BahiaRT, the robotics team at Bahia State University, Brazil."
portfolio:
  ordem: 1
  periodo: "2023"
  destaque: true
  serve: "teams that need working technology and the knowledge to maintain it."
  capa_alt: "Three assembled robots without their covers, circuit boards exposed, with the black uniforms behind them."
  stack: ["ESP32", "ESP-NOW", "Python", "OpenCV", "Fusion 360", "3D printing"]
---

BahiaRT, the robotics team at UNEB, wanted a new platform for IEEE Very Small Size Soccer: three small robots per team, playing on their own. In 2023, Project Neon (UFABC) was hired to build the robots and transfer the technology, so BahiaRT could maintain and improve it without outside help.

**Delivered:** assembled robots based on BERG (LARC 2022) with a new board; a technical course with slides, handouts, video lessons and code; and hands-on support to get the code running with the students.

## The robot

{{< figure src="robo-pecas.webp" alt="Three robot parts as 3D models: the chassis with four columns, the board with the motor holder, and the uniform, a box that wraps the robot." caption="Chassis, motor holder on the board, and uniform." >}}

{{< galeria >}}
{{< figure src="robo-aberto.webp" alt="Robot without its uniform: black circuit board on top, four gray columns and two wheels on the sides." caption="Assembled robot, without the uniform." >}}
{{< figure src="placa.webp" alt="Board seen from above, with the ESP32 on the right, the red motor driver in the center, the blue sensor above it and the power switch in the corner." caption="The 2023 board, seen from above." >}}
{{< /galeria >}}

{{< figure src="uniformes.webp" alt="Six black uniforms stacked in a pyramid, with the BahiaRT emblem in relief." caption="3D printed uniforms, with the BahiaRT emblem in relief." >}}

The structure is 3D printed in PLA (Fusion 360) and built to survive collisions and be easy to repair. The board holds the ESP32, the motor driver (TB6612FNG) and a motion sensor (MPU-6050), all plug-in modules: if one burns out, you just swap it.

## How it plays

A camera films the field and the vision software works out each robot's position and angle, plus the ball's. A Python program decides the movement, turns the direction into a speed for each wheel and sends the commands through an ESP32 (ESP-NOW). The FIRASim simulator lets the team test strategy before the hardware is ready.

## The course

Three lessons: simulation with FIRASim (UDP, Protobuf, potential fields), computer vision (VSS-Vision, calibration, identification) and ESP-NOW communication.

## My role

I was responsible for the project with the client: I signed the proposal and defined the scope and syllabus. I also covered the simulation and mobile robot control content. Electronics, mechanics, assembly and the vision and communication lessons were done by my Project Neon teammates.

## Result

Delivered in 2023. In October of that year, BahiaRT [competed in the category](https://www.acso.uneb.br/bahiart/index.php?n=Main.Achievements) at the Brazilian Robotics Competition in Salvador.
