# First ML Product

This repository contains the complete implementation for Lab 01: First ML Product.

## Setup Instructions

1. Create a virtual environment:
   ```bash
   python -m venv venv
   ```
2. Activate the virtual environment:
   - Windows: `venv\Scripts\activate`
   - Linux/macOS: `source venv/bin/activate`
3. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```
4. Train the model:
   ```bash
   python train.py
   ```
5. Run tests:
   ```bash
   pytest -v
   ```
6. Build and run using Docker Compose:
   ```bash
   docker compose up --build -d
   ```
