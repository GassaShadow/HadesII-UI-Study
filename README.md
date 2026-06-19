# HadesII-UI-Study

> Advanced UI Programming and Technical Art study in Unreal Engine 5 featuring procedural UI materials, custom HLSL shaders, data-driven systems, and complex interface animations inspired by Hades II.

This project explores advanced UI and Technical Art workflows in Unreal Engine 5 through the recreation and expansion of several production-level interface systems. The focus is on developing reusable and scalable solutions using Materials, HLSL, UMG, Blueprint architecture, and Data-Driven design.

The study includes procedural radial counters, animated card grids, dynamic hand feedback shaders, custom masking workflows, and visual effects systems designed to closely replicate the responsiveness and polish found in modern AAA interfaces.




https://github.com/user-attachments/assets/699eb756-ff09-4e2f-8dcf-efb9d5ace250





---

## ✨ Features

### Procedural Radial Counter

A fully material-driven radial counter with exposed parameters for:

* Fill Amount
* Arc Length
* Rotation
* Thickness
* Dynamic Animation Control

Designed to be reusable across multiple UI contexts without requiring additional textures.

### Data-Driven Card Generation

A scalable card generation pipeline powered by Unreal Engine Data Tables.

Features:

* Automatic card creation
* Data-driven content management
* Easy expansion for new cards
* Decoupled UI and gameplay data

### Interface Visual Effects

Custom UI visual effects inspired by Hades II, including:

* Equip animations
* Saturation transitions
* Spiral Blur effects
* Soft edge outlines
* Material-based highlights

### HLSL Hand Shader

Custom HLSL shader created for the 3D hand model.

Features:

* Dynamic bone filling
* Real-time pulse feedback
* Hover interaction effects
* Cost visualization through emissive highlights
* Bloom-based visual feedback

### Advanced Grid Hover System

Custom hierarchy solution designed to overcome common UMG Grid Panel limitations.

Features:

* Dynamic Layer Management
* Runtime Z-Order adjustments
* Overlapping hover animations
* No clipping between adjacent cards

### Custom Mask Workflow

Creation of optimized masks using Photoshop to support:

* Procedural effects
* UI transitions
* Material animations
* Advanced VFX integration

---

## 🛠️ Technologies

* Unreal Engine 5
* UMG
* Blueprint Visual Scripting
* Material Graph
* HLSL
* Custom Material Nodes
* Data Tables
* Adobe Photoshop

---

## 📸 Technical Showcase

### HLSL Hand Feedback

*(GIF showing pulse and glow reactions when hovering cards)*

### Procedural Radial Counter

*(GIF showing parameterized fill and animation controls)*

### Card Hover Animation System

*(GIF showing dynamic overlap and hierarchy correction)*

### Equip VFX & Saturation Effects

*(GIF showing card selection and visual feedback)*

---

## 🎯 Learning Goals

This project was created to deepen practical knowledge in:

* UI Programming
* Technical Art
* Shader Development
* Material Authoring
* Data-Driven Systems
* Unreal Engine Architecture
* Production-Level UI Workflows

---

## 🏆 Credits

This study was initially developed during the mentorship program **"[Hades II – Advanced UI Assets in Unreal: Beyond the HUD](https://bthud.com/)"** led by [Stéfano Girardelli](https://www.linkedin.com/in/stefanogirardelli/).

The original mentorship focused on building the animated hand material using ID Maps and dynamic cost visualization. Following the program, the project was significantly expanded with additional systems, shaders, UI architecture improvements, and visual effects developed independently as a personal technical study.

Special thanks to [Stéfano Girardelli](https://www.linkedin.com/in/stefanogirardelli/) for the mentorship and guidance.

This project is an educational and technical study inspired by the interface design and visual direction of [Hades II](https://www.supergiantgames.com/games/hades-ii/) by [Supergiant Games](https://www.supergiantgames.com/).
