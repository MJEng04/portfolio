# Martin Ofori: Software Engineering Portfolio

I'm a final-year BSc (Hons) Software Engineering student at Nottingham Trent University, focused on backend development. I'm looking for a graduate software engineering role starting in 2027.

These are university projects, so the source code is private. I'm happy to talk through the design and my decisions.

| Project | Tech | Result |
|---|---|---|
| [Event Booking Platform](#event-booking-platform) | C#, ASP.NET Core, SQLite, JavaScript | First |
| [Cloud File Storage and Load Balancer](#cloud-file-storage-and-load-balancer) | Java, JavaFX, MySQL, Docker Compose | First |
| [GPS Data Parser](#gps-data-parser) | C++, Boost.Test, Git, Jenkins | Completed |
| [Warehouse Inventory System](#warehouse-inventory-system) | C++, STL | First |
| [Cost-Aware LLM Gateway](#cost-aware-llm-gateway) | Python | Planning stage |

---

## Event Booking Platform

A website for browsing and booking events, running on a REST API I built. The API was developed from starter code provided by the university.

```mermaid
flowchart LR
    A[Website] -->|HTTP requests| B[ASP.NET Core API]
    B --> C[(SQLite)]
```

**What I built**
- REST endpoints for events, organisers, comments, messages and bookings
- Token-based authentication, with different permissions for guests, users and administrators
- A responsive website connected to the API

---

## Cloud File Storage and Load Balancer

A desktop application that encrypts files, splits them into chunks and shares them across storage containers.

```mermaid
flowchart LR
    A[JavaFX app] --> B[Load balancer]
    B --> C[Storage container 1]
    B --> D[Storage container 2]
    H[Health checks] --> B
    A --> E[(MySQL)]
```

**What I built**
- Three scheduling algorithms: Round Robin, First Come First Served and Shortest Job Next
- Health checks, so files only go to storage that is available
- 1 MB file chunking with AES-256 encryption and checksums
- PBKDF2 password hashing
- File sharing with read and write permissions
- Activity logging and a performance metrics dashboard
- A Docker Compose setup running MySQL and two storage containers

**What I'd improve:** add file locking, so two users can't change the same file at the same time.

---

## GPS Data Parser

Maintenance and testing work on an existing C++ codebase that processes GPS data. I completed this project on my own.

**What I did**
- Extended, debugged and refactored the parser using test-first development, with all provided automated tests passing
- Configured linked Jenkins jobs to build the code and run its tests automatically
- Designed unit tests that exposed bugs in two developers' competing implementations

---

## Warehouse Inventory System

A console application for managing products, staff and orders.

**What I built**
- Separate access for managers and employees
- A layered design that keeps the interface, business logic and data storage apart
- Stock checks, with stock updated automatically when an order is completed
- Inventory and order reports exported to CSV

**What I'd improve:** add more automated tests around stock and order handling.

---

## Cost-Aware LLM Gateway

My final-year project, due April 2027. **This is at the planning stage and hasn't been built yet.**

The plan is a Python gateway that sends each step of an AI agent's workflow to a smaller or larger language model, to reduce cost without losing too much quality. I'll test it with a 32-task benchmark against two fixed-model baselines.

---

## Contact

martinofori169@gmail.com
