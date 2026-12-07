# University Projects

A collection of Java projects developed as university coursework, covering object-oriented programming, file processing, multithreading, and desktop game development.

## Projects at a Glance

| Project | Description | Main Concepts |
|---|---|---|
| [Order & Installment Processing](./Project1_6680091) | Processes product orders, discounts, loyalty points, and installment payments | OOP, file I/O, exception handling, sorting |
| [Travel Management Simulation](./Project2_6680091) | Simulates travel agencies assigning customers to tours and destinations | Threads, synchronization, `CyclicBarrier` |
| [Bartender Game](./Project3_6680091-2) | Provides an interactive interface for creating and serving drinks | Java Swing, event handling, inheritance |

## 1. Order & Installment Processing

A console application that reads product, order, and installment information from text files and produces detailed payment calculations and sales summaries.

### Features

- Reads comma-separated product, order, and installment data.
- Validates input and skips invalid records with error messages.
- Calculates order subtotals, discounts, installment interest, and monthly payments.
- Tracks customer loyalty points and applies discount rules.
- Summarizes products by units sold and customers by remaining points.
- Selects a random lucky draw winner for each product with eligible orders.

### Technical Highlights

Uses abstract classes, inheritance, method overriding, custom exceptions, `ArrayList`, and `Comparable` to organize and process data.

**Main file:** `Project1_6680091/NewMain.java`

## 2. Travel Management Simulation

A console simulation in which travel agencies receive customers, assign them to tours, and tour operators transport them to destinations over several simulated days.

### Features

- Loads simulation settings from a configuration file.
- Generates random customer arrivals for each agency.
- Assigns customers to randomly selected tours based on available seats.
- Runs agencies and tour operators as separate threads.
- Coordinates daily simulation stages using `CyclicBarrier`.
- Tracks destination visitor counts.
- Prints daily activity and a final tour summary ranked by total customers.

### Technical Highlights

Demonstrates thread creation, shared data, synchronized methods and blocks, barrier coordination, and configurable simulations.

**Main file:** `Project2_6680091/NewMain.java`

## 3. Bartender Game

A Java Swing game interface where players drag ingredients to a bartender, mix a drink, select a glass, and serve it.

### Features

- Supports Rooftop, Beach, Maid Cafe, and Thai Temple Festival themes.
- Provides common ingredients and theme-specific drinks and toppings.
- Supports dragging ingredients to the bartender.
- Tracks drink volume with a limit of seven shots.
- Includes pouring, shaking, serving, and glass selection interactions.
- Provides background music and sound effect controls.
- Connects the serving flow to a results screen.

### Controls

| Action | Control |
|---|---|
| Select an ingredient | Drag it to the bartender |
| Pour | `Space` |
| Shake | `Enter` |
| Serve / open glass selection | `S` |
| Confirm selected glass | `Enter` |
| Open results after serving | `R` |

### Technical Highlights

Uses Swing and AWT, mouse and keyboard listeners, abstract classes, inheritance, and reusable interface components.

**Included files:** `Element.java` and `GameFrame.java`

**Repository status:** This folder contains part of the game. Referenced classes such as `MyConstants`, `MyImageIcon`, `MySoundEffect`, and `Result`, along with image/audio assets and a launch entry point, are needed to build and run the complete game.

## Technologies

- Java
- Java Collections Framework
- Java file I/O
- Java concurrency utilities
- Java Swing and AWT

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Wipavee-Buttayothee/University-Project.git
   ```

2. Open the source files in a Java IDE such as IntelliJ IDEA, Eclipse, or NetBeans.
3. Use a recent JDK; JDK 17 or later is recommended for the language features and APIs used.
4. Configure package folders and input file paths before running the console projects.
5. Run the relevant `NewMain` class.

### Input File Setup

The console projects currently use paths under `src/main/Java/`. Either recreate that folder structure or update the path strings to match your local setup.

- **Project 1:** The code initially requests `product.txt`, `installment.txt`, and `order.txt`, while the repository contains `products.txt`, `installments.txt`, and `orders.txt`. Update the filenames in the code or enter the supplied filenames when prompted.
- **Project 2:** The code initially requests `config.txt`, while the repository contains `config_1.txt`. Update the filename or enter `config_1.txt` when prompted.

## Learning Outcomes

These projects explore how to model application data with classes, validate external input, coordinate concurrent tasks, and build interactive desktop interfaces.

## Acknowledgments

Developed as university coursework. These projects include collaborative work; contributor details are recorded in the source comments and project readme files where provided.
