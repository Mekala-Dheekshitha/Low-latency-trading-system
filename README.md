# Low Latency Trading System

A modular trading system developed using **C++**, designed around order processing, order matching, request handling, and real-time communication.

The project explores the core components of a trading platform, with a C++ backend supported by database-handling and WebSocket modules and a web-based frontend.

---

## Table of Contents

- [Overview](#-overview)
- [System Architecture](#-system-architecture)
- [Core Components](#-core-components)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Future Improvements](#-future-improvements)

---

## Overview

Financial trading systems need to process incoming orders, manage requests, and coordinate order execution efficiently.

This project implements a modular trading-system codebase with separate components for:

- Order representation and management
- Order processing
- Matching engine operations
- Request processing
- Database interaction
- WebSocket-based communication
- Frontend interaction

The system is organized to separate major responsibilities, making the codebase easier to understand, maintain, and extend.

## System Architecture

The project is organized into three major areas:

### 1. Trading Engine (C++)

The core backend contains the primary trading-related modules, including order handling, processing, and matching.

### 2. Communication and Data Handling

Dedicated modules handle database-related operations, incoming requests, and WebSocket communication.

### 3. Frontend

The frontend directory contains the web interface components, including PHP, HTML, CSS, JavaScript, and supporting assets.

---

## Core Components

| Component | Responsibility |
|---|---|
| `Main.cpp` | Application entry point |
| `Order.cpp` | Order representation |
| `Limit.cpp` | Limit-related operations |
| `MatchingEngine.cpp` | Order matching functionality |
| `OrderProcessor.cpp` | Order processing |
| `RequestProcessor.cpp` | Request handling |
| `DatabaseHandler.cpp` | Database interaction |
| `WebSockets.cpp` | WebSocket communication |
| `headers.hpp` | Shared header definitions |

### Backend

The `backend/` directory contains backend-related implementation files.

### Frontend

The `frontend/` directory contains the web interface, styling, scripts, and PHP pages.

---

## Technology Stack

| Technology | Usage |
|---|---|
| C++ | Core trading-system implementation |
| PHP | Frontend/server-side components |
| HTML5 | Web page structure |
| CSS3 | Interface styling |
| JavaScript | Frontend interactions |
| WebSockets | Communication module |
| Makefile | Build configuration |

---

## Project Structure

```text
Low-latency-trading-system/
│
├── Main.cpp
├── Order.cpp
├── Limit.cpp
├── MatchingEngine.cpp
├── OrderProcessor.cpp
├── RequestProcessor.cpp
├── DatabaseHandler.cpp
├── WebSockets.cpp
├── headers.hpp
├── makefile
│
├── backend/
│
├── frontend/
│   ├── images/
│   ├── frontPage.php
│   ├── login.php
│   ├── orders.php
│   ├── register.php
│   └── styles.css
│
├── Submission/
│
└── README.md
```

---

## Getting Started

### Prerequisites

- C++ compiler supporting the language features used in the project
- GNU Make
- PHP runtime for the PHP-based frontend components
- Any additional dependencies specified in the project build configuration

### Clone the Repository

```bash
git clone https://github.com/Mekala-Dheekshitha/Low-latency-trading-system.git
```

### Navigate to the Project

```bash
cd Low-latency-trading-system
```

### Build

Review the Makefile for the configured build target and dependencies.

If the default Makefile target is configured:

```bash
make
```

### Run

Execute the application using the command or target configured in the Makefile.

---

## Future Improvements

Potential areas for further development include:

- Optimizing order-processing and matching operations
- Improving execution efficiency and reducing processing overhead
- Adding comprehensive order validation and error handling
- Strengthening concurrent request handling
- Introducing latency measurement and performance benchmarking
- Expanding automated testing and system monitoring

---

## Project Objective

The objective of this project is to explore the design and implementation of a modular trading system while gaining practical experience with C++, backend architecture, order processing, and real-time communication.

---

**Developed by Mekala Dheekshitha**

[GitHub Repository](https://github.com/Mekala-Dheekshitha/Low-latency-trading-system)