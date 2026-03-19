# MyDoc - Clinic Booking System Design

## Overview
This repository contains the complete **Software Requirements Document (SRD)** and **System Design Specification** for **MyDoc**, an application designed for private clinics to manage medical appointments.

The project follows a structured software engineering approach, covering everything from initial domain analysis to detailed architectural planning.

## Key Features Analyzed
* **Multi-role System:** Dedicated workflows for Patients, Doctors, and Administrators.
* **Appointment Management:** Real-time booking, cancellation, and medical outcome logging.
* **Security & Logs:** Comprehensive risk assessment including DoS, identity theft protection, and centralized logging.
* **Automated Notifications:** Email reminder system for patients.

## Design & Architecture
The system is designed using a **3-tier Client-Server architecture**:
1. **Client Tier:** Web interface for user interaction.
2. **Application Tier:** Distributed specialized servers (Login, Registration, Patient/Doctor/Admin logic) managed by a **Broker pattern** for decoupling.
3. **Data Tier:** Persistent storage using a DBMS with a separate server for security logs.

## Contents of the Documentation
* **Requirements Analysis:** Functional (R1F-R23F) and Non-Functional (R1NF-R15NF) requirements.
* **UML Diagrams:** Use Case, Sequence, and Class diagrams for all main operations.
* **Risk Management:** Asset valuation and threat/control matrix.
* **Testing Plan:** Unit testing strategies using JUnit templates.

## Authors
* Marco Betelli
* Nicola Ceccarini
* Ulisse Steccanella
