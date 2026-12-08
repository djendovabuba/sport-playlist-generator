# Sport Playlist Generator

## Overview

A Java desktop application designed to generate music playlists based on selected sports and physical activities.

The application uses Java Swing to provide a graphical user interface and randomly selects songs from predefined music collections associated with different activities.

## Features

- Activity-based music playlist generation.
- Random selection of five songs from predefined music collections.
- Support for seven sports and physical activities.
- Generation of new playlists.
- Graphical user interface with multiple application windows.
- User registration and login interfaces.
- Basic form validation and experimental text-based user data storage.

## Supported Activities

- Fitness
- Running
- Spinning
- Ballet
- Hip-hop dancing
- Ballroom dancing
- Latin dancing

## Technologies and Programming Concepts

- Java
- Java Swing
- Object-oriented programming
- Event-driven programming
- Graphical user interface development
- Arrays
- Random number generation
- Regular expressions
- File handling
- Exception handling
- Apache NetBeans
- Apache Ant

## Project Structure

| Component | Description |
|---|---|
| `Vhod.java` | Application entry point and login interface |
| `SuzdaiProfil.java` | User registration interface |
| `ProformaSportove.java` | Sports selection interface |
| `SportNaDenq.java` | Daily activity selection |
| `PlaylistOfTheDay.java` | Random playlist generation and display |
| `.form` files | NetBeans graphical interface definitions |
| `nbproject/` | NetBeans project configuration |
| `build.xml` | Apache Ant build configuration |

## Getting Started

### Requirements

- JDK 13 or later
- Apache NetBeans IDE (recommended)

### Running with NetBeans

1. Clone or download the repository.
2. Open the project in Apache NetBeans.
3. Set `Proekt.Vhod` as the main class if necessary.
4. Build and run the project.

### Running from the Command Line

From the project root directory:

```bash
mkdir -p out
javac -encoding UTF-8 -d out src/Proekt/*.java
java -cp out Proekt.Vhod
```

## Project Status

This is an early educational project developed to explore Java programming, graphical user interfaces, event handling, and basic application development.

The playlist generator uses predefined song collections rather than external music streaming APIs. The account management functionality is an experimental implementation and is not intended for production use.

The original graphical interface is in Bulgarian.

## Authors

- Blagovesta Dzhendova
- Victoria Stefanova

This project was developed collaboratively
as an educational Java application.
