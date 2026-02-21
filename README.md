# Reasoning Gap Engine – Midterm Prototype

## Overview

This project demonstrates a Reasoning Gap Engine that interprets structured interaction telemetry and returns an enriched analysis of exploration patterns.

The system simulates how a financial decision-support tool could analyze user interaction signals and generate a structured coverage summary using machine learning.

The focus of this prototype is:

- Device connectivity between two processes
- Data enrichment using an LLM
- Clear data flow and system architecture
- Structured pseudocode describing core logic

The system diagram with pseudocode is included in the PDF file.

---

## System Architecture

The system consists of two separate processes:

### Process A – Sensor Simulator (Terminal 1)
- Loads predefined session telemetry (JSON).
- Sends the data to the Gap Engine using a REST POST request.
- Receives the enriched result.
- Displays a simple console-based coverage summary.

### Process B – Gap Engine Service (Terminal 2)
- Exposes a REST endpoint (`POST /analyze`).
- Validates the incoming telemetry.
- Derives structured features from the input.
- Calls an LLM to interpret exploration patterns.
- Returns an enriched JSON response containing:
  - Coverage map
  - Pattern label
  - Summary text

---

## Data Flow

1. Process A sends a JSON telemetry packet to Process B via REST.
2. Process B:
   - Validates the schema.
   - Normalizes and transforms input data.
   - Calls the LLM to generate enriched interpretation.
3. Process B returns a structured JSON result.
4. Process A displays the result visually in the terminal.

The LLM transforms structured telemetry into semantic interpretation, satisfying the data enrichment requirement.

---

## Diagram and Pseudocode

The system diagram and pseudocode are included in:

**system_diagram.pdf**

The diagram illustrates:
- System functionality
- Data flow
- Where data is transformed
- How components communicate
- Core pseudocode for the Gap Engine service

---

## Summary

This prototype demonstrates:

- Communication between two processes via REST
- Structured data transformation
- Machine learning–based enrichment
- Visual output
- Clear architectural design

The system is intentionally minimal to focus on clarity, correctness, and architectural soundness.
