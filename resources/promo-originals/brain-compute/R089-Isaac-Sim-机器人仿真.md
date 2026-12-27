---
id: R089
title: Isaac Sim 机器人仿真
org: NVIDIA
category: 大脑与算力
type: 仿真平台
date: 2026
source: https://developer.nvidia.com/isaac/sim
fetched: 2026-12-27
fetch_status: ok
---

# Isaac Sim 机器人仿真

> 来源：<https://developer.nvidia.com/isaac/sim>　|　公司/机构：NVIDIA　|　类型：仿真平台　|　日期：2026
> 用途：高保真仿真 + 合成数据；讲「为什么训练机器人需要数字孪生」。

---
## NVIDIA Isaac Sim

NVIDIA Isaac Sim™ is an open source reference framework built on NVIDIA Omniverse ™ libraries for robotics simulation, testing, and synthetic data generation in physically based virtual environments.

Isaac Sim is fully extensible and agent-compatible, so developers can build custom OpenUSD -based simulators, integrate framework capabilities into existing testing and validation pipelines, or automate workflows.

Ready to get started?

Download Now From GitHub Get Isaac Sim on Brev Access Skills

### How Isaac Sim Works

Isaac Sim can ingest data from multiple sources—such as computer-aided design (CAD), Unified Robot Description Format (URDF), or real-world captures using NVIDIA Omniverse NuRec and Isaac™ Teleop—and convert it into USD. You can then assemble simulation scenes by assigning materials, enabling physics, and configuring robot and sensor models. From there, robots can be used with NVIDIA Isaac™ Lab for robot learning and simulated in Isaac Sim.

Isaac Sim also supports controllable synthetic data generation, letting you build custom data pipelines that complement your existing data sources. This data can be further augmented with NVIDIA Cosmos™ world foundation models or agent skills for synthetic data generation . Finally, you can train perception and mobility stacks in simulation and evaluate the end-to-end system in Isaac Sim using software-in-the-loop or hardware-in-the-loop testing.

NVIDIA NeMo Retriever collection of NIM microservices are used to build optimized ingestion and retrieval pipelines for highly accurate information retrieval at scale.

#### Isaac Sim Documentation

Browse documentation and learn how to get started on Isaac Sim.

#### Robotics Simulation Overview

Learn how robotics simulation helps developers virtually train, test, and validate robots, and the advantages of a simulation-first approach.

#### Isaac Sim Courses

Gain a foundational understanding of core robotics concepts and explore essential workflows in simulation and robot learning with hands-on training in Isaac Sim™ and Isaac Lab.

#### Isaac Sim Office Hours

Stay informed with our recurring Office Hours that cover in-depth topics with experts and customers using Isaac Sim.

### Get Started With Isaac Sim

#### Set Up Your System

Check to see if your machine meets the system requirements and compatibility, then get started by installing Isaac Sim.

#### Take the Self-Paced Course

In this beginner course, you will learn how to build a simple robot, apply physics properties, integrate advanced sensors, and troubleshoot common issues in Isaac Sim.

#### Connect With the Community

Engage with the Isaac Sim community by joining the NVIDIA forum. Find answers for troubleshooting and post your own questions.

### Extend Isaac Sim Workflows

#### NVIDIA Cosmos

NVIDIA Cosmos is a platform comprising state-of-the-art generative world foundation models , and a video processing pipeline built to accelerate the development of physical AI systems.

#### NVIDIA Isaac™ Lab

Train your robot policy in the Isaac Lab open source unified framework for robot learning.

#### NVIDIA Physical AI Dataset

Unblock data bottlenecks with the NVIDIA Physical AI Open Datasets, composed of validated data used to build NVIDIA physical AI—now freely available to developers on Hugging Face.

#### NVIDIA Isaac Capture

With NVIDIA Isaac Capture, robotics developers can collect high-quality demonstrations in the real world and through simulation to train, test, and evaluate robot policies in NVIDIA Isaac Sim and Isaac Lab.

### Starter Kits

#### Neural Reconstruction and Rendering With NVIDIA Omniverse NuRec

Turn real world sensor data into interactive simulation with NuRec using 3D Gaussian Splatting-based rendering for enhanced efficiency and accuracy.

- Getting Started With Neural Rendering

- How to Instantly Render Real-World Scenes in Interactive Simulation

- 3DGUT: Enabling Distorted Cameras and Secondary Rays in Gaussian Splatting

- Reconstruct a Scene in NVIDIA Isaac Sim Using Only a Smartphone

- Simulate Robotic Environments Faster with NVIDIA Isaac Sim and World Labs Marble

#### Realistic Physics Simulation

Model the physical behavior of objects and systems foundational to physical AI. Isaac Sim  can simulate rigid body and vehicle dynamics, multi-joint articulation, SDF colliders, and more for realistic physics simulation

- Physics Simulation Use Cases

- Physics Simulation Fundamentals

- Getting Started Guides for Sensor Simulation

- NVIDIA® PhysX®

- Newton

#### Scalable Synthetic Data Generation

Bootstrap AI model training with synthetic data. Generate training data by randomizing attributes like lighting, reflection, color, and position of scene and assets.

- Synthetic Data Generation Use Cases

- Omniverse Replicator Getting Started Guide

- Agent Skills for Synthetic Data Generation

- Scaling Action Recognition Models With Synthetic Data Blog

#### ROS Support

Custom ROS2 messages and URDF/MJCF are now open-source. Get support for custom ROS messages that allow standalone scripting to manually control the simulation steps.

- URDF Importer Getting Started Guide

#### Robotics Learning

Virtually train, test, and validate robotics systems using NVIDIA Isaac Lab.

- Isaac Lab Whitepaper

- Isaac Lab Reference Architecture

- Isaac GR00T for Synthetic Manipulation Motion Generation

#### SimReady Assets

Prepare and validate 3D assets to build simulation worlds for physical AI.

- Isaac Lab Whitepaper

- Isaac Lab Reference Architecture

- SimReady Agent Skills and Content Libraries

- SimReady Central Library to Build Simulation-Ready worlds

### Isaac Sim Learning Library

### Latest Robotics News

### More Resources

#### Explore the Community

#### Get Training and Certification

#### Join the Program for Startups

### FAQ

Yes, Isaac Sim is free to use, licensed as open source under Apache 2.0 and available on GitHub. With Isaac Sim, which can be used for free with Isaac Sim under the NVIDIA Isaac Sim Additional Software and Materials License .

Yes, ISVs can integrate Isaac Sim into their software solutions with Omniverse Kit. While Isaac Sim is open-source and can be distributed freely, distribution of Omniverse Kit requires a separate license with NVIDIA, which is available via an Omniverse Enterprise subscription. This license grants the rights to redistribute, sublicense and and support Omniverse Kit as part of Isaac Sim within your product.

You can import 3D robot models using OnShape, URDF, MJCF, and ShapeNet Importers and through CAD converter. Please refer to the documentation for more details.

Yes, you can connect Isaac Sim to ROS/ROS2 using the Isaac ROS/ROS2 Bridge Extensions. Please refer to the documentation for more details.

Yes, you can access Isaac Sim on Brev, which gives one-click access to NVIDIA GPU instances on popular cloud platforms. You can also download it as a  container from NGC and run it on your preferred CSP (cloud service provider). For AWS users, the Isaac Sim container is available on the AWS marketplace for easy deployment. While Isaac Sim is free to deploy on AWS EC2 for development and research purposes, you'll still need to pay for any AWS EC2-related services and fees.

Isaac Lab is an open-source, lightweight reference application built on the Isaac Sim platform specifically optimized for robot learning at scale. Learn more about Isaac Lab here .

Annotators can include RGB, bounding box, instance segmentation, semantic segmentation, and more. The annotated data can be exported in COCO and KITTI formats .

Isaac Sim can be easily scaled to multiple GPUs for faster simulations. Learn more here .

### Get started today with NVIDIA Isaac Sim today.

Download Isaac Sim Download Container
