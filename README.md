# Clebsch-Gordan Coefficient Calculator

Desktop application built with C# and WPF for calculating and visualizing Clebsch-Gordan coefficients used in quantum mechanics and angular momentum coupling.

This project demonstrates mathematical modeling, quantum mechanics visualization, and desktop application development using Windows Presentation Foundation (WPF) and C#.

---

# Features

* Calculates allowed total angular momentum values `j`
* Generates valid magnetic quantum number values `m`
* Displays valid `m1` and `m2` combinations
* Visualizes Clebsch-Gordan coefficient expansions
* Includes angular momentum interval calculations
* Dynamic ComboBox selection system
* Interactive desktop graphical interface
* Ascending and descending operator visualization
* Reset and cleanup functionality
* Mathematical expression formatting

---

# Technologies Used

* C#
* WPF (Windows Presentation Foundation)
* .NET
* Visual Studio
* Git & GitHub

---

# Project Architecture

The project follows a modular desktop application structure.

```text id="k77gy3"
ClebschGordan
│
├── Clebsh/
│   ├── IntervaloSuma.cs
│   ├── ListaMomentosTotales.cs
│   ├── MomentosJ1yJ2.cs
│   ├── CalculoCoeficientesClebsh.cs
│   ├── Limpieza.cs
│   └── MainWindow.xaml
│
├── screenshots/
│
├── Clebsh.sln
└── README.md
```

---

# Mathematical Model

The application calculates valid angular momentum coupling intervals using:

```text id="7v1b4y"
|j1 - j2| ≤ j ≤ j1 + j2
```

It then generates:

* Allowed total angular momentum values `j`
* Allowed magnetic quantum numbers `m`
* Valid combinations of `m1` and `m2`

The software also builds Clebsch-Gordan coefficient expansions dynamically.

---

# Core Components

## `IntervaloSuma.cs`

Calculates the maximum angular momentum interval.

```csharp id="m3vs66"
public static int CalcularSuma(int j1, int j2)
```

---

## `ListaMomentosTotales.cs`

Generates:

* Valid total momentum values
* Allowed magnetic quantum number ranges
* Dynamic formatted output for visualization

---

## `MomentosJ1yJ2.cs`

Handles:

* Valid `m1` values
* Valid `m2` values
* Formatting for display inside the UI

---

## `CalculoCoeficientesClebsh.cs`

Main mathematical engine responsible for:

* Clebsch-Gordan coefficient expansion generation
* Combination validation
* Expression formatting
* Dynamic coefficient visualization

---

## `Limpieza.cs`

Resets the application state:

* Clears textboxes
* Clears ComboBox selections
* Resets generated results
* Restores controls to initial state

---

# Application Screenshots

## Initial Interface

![Initial Interface](screenshots/initial-interface.png)

---

## Basic Calculation

![Basic Calculation](screenshots/basic-calculation.png)

---

## High Angular Momentum Calculation

![High Angular Momentum Calculation](screenshots/high-angular-momentum-calculation.png)

---

## Visual Studio Project

![Visual Studio Project](screenshots/visual-studio-project.png)

---

# Example

Input:

```text id="a8qkww"
j1 = 1
j2 = 2
```

Generated interval:

```text id="bw78o5"
j = 1, 2, 3
```

Possible magnetic quantum numbers:

```text id="d5jr0s"
m = -j ... +j
```

The application then generates valid Clebsch-Gordan coefficient combinations dynamically.

---

# Running the Project

## 1. Clone the repository

```bash
git clone https://github.com/AdrielHa/clebsch-coefficient-calculator-Gordon.git
```

---

## 2. Open the solution

Open:

```text id="98xv0y"
Clebsh.sln
```

using Visual Studio.

---

## 3. Build the project

Inside Visual Studio:

* Select `Debug`
* Press `F5`

or click:

```text id="stakkl"
Start Debugging
```

---

# Learning Objectives

This project was built to practice:

* Quantum mechanics visualization
* Clebsch-Gordan coefficient representation
* WPF desktop application development
* C# object-oriented programming
* Mathematical expression formatting
* Dynamic UI interaction
* Scientific software development

---

# Author

Adriel Yulissa Hernández Albarrán

Background in Physics with experience in:

* Scientific computing
* Quantum mechanics
* Data analysis
* Mathematical modeling
* Desktop application development
* Numerical methods
