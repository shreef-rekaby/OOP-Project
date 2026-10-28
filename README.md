# 2D & 3D Geometric Shape Engine & Visualizer

A Java-based geometric processing and visualization application built with Object-Oriented Programming (OOP) principles and Java Swing/AWT. The system reads batch shape configurations from a file, computes mathematical metrics (surface area, perimeter, and volume), renders shapes dynamically via graphical windows, and exports aggregate metrics to an output file.

---

## 📌 Features

- **Object-Oriented Architecture:** Designed using abstract classes, inheritance, encapsulation, and interfaces (`Drawable`, `Shape`, `ThreeDShape`, `Circle`, `Cube`).
- **Dynamic Graphical Rendering:** Uses Java Swing (`JFrame`) and AWT (`Graphics`) to draw 2D circles and isometric 3D wireframe cubes.
- **Robust File I/O:** 
  - Reads and validates batch shape definitions from an input file (`input.txt`).
  - Guards against invalid inputs (e.g., negative dimensions, corrupted tokens, non-existent files).
  - Persists computed aggregate metrics (total surface area) to `sumAreas.txt`.
- **Polymorphic Calculations:** Computes perimeter, surface area, and volume across distinct 2D and 3D shapes seamlessly via polymorphism.

---

## 🏗 Class Hierarchy & Architecture

```text
               <<interface>>
                 Drawable
                    ▲
                    │
                 Shape (abstract)
                /       \
               /         \
            Circle     ThreeDShape (abstract)
                           │
                          Cube

 GUI Visualizers:
 - DrawCircle (extends JFrame) -> Renders 2D circular graphics
 - DrawCube   (extends JFrame) -> Renders 3D wireframe cube projection
