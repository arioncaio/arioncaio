<div align="center">

<img src="assets/header.svg" alt="Arion Caio — Staff Software Engineer · Software Architect" width="100%">

</div>

<br>

I design, build and operate systems end to end — from **distributed cloud services** down to **native media engines** and the **Linux kernel**. Primarily **Go**, with low-level systems work in **C** and computer vision in **Python / ML**. I'm most useful where the problem is hard and low-level.

<br>

## Selected work

### 🎥 Real-time video & streaming infrastructure
- **Native media engine (C)** — RTSP ingest → transcode → RTMP / WebRTC delivery, built on **libav at the API level** with **VAAPI hardware acceleration** (not CLI pipelines).
- **Distributed services (Go)** around it — real-time delivery, WebSocket, async workers, orchestration across cloud and edge.
- **Real-time computer-vision pipelines** on edge devices.

> **Hard parts:** low-latency, hardware-accelerated transcoding at scale · real-time CV · multi-service orchestration.

### 🧩 Distributed backend platforms
- High-throughput **Go microservices** — APIs, **real-time tracking** (WebSocket), event-driven workers (push, e-mail, notifications), message queues.
- Event-driven architecture, third-party integrations, containerized and orchestrated.

### 🔌 Embedded Linux & edge
- Custom Linux images for **ARM SBCs** — kernel builds, **GPU (PowerVR) + NPU** bring-up, driver / firmware debugging, hardware video decode.
- **Open source ▸** [**Orange Pi Zero 4 — Ubuntu image with GPU + NPU working**](https://github.com/arioncaio/orangepi-zero-4-desktop-resolute)
- IoT & energy monitoring over **Modbus / MQTT / Home Assistant**; network automation (**MikroTik RouterOS**, **UniFi OS**).

<br>

## How I work

Architecture-first, **end-to-end ownership** — I design the system, build the hard parts in-house, and run them in production. Comfortable from the **kernel to the cloud**.

## Core stack

`Go` · `C` · `Python` · `PHP / Symfony` · `PostgreSQL` · `MongoDB` · `Redis` · `RabbitMQ` · `Docker` · `Kubernetes` · `Linux` · `libav / VAAPI` · `OpenCV` · `TensorFlow`
