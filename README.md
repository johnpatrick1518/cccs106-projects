# CCCS 106 Projects 
Application Development and Emerging Technologies  
Academic Year 2025-2026

## Student Information 
**Student Name:** John Patrick Panoy
**Section:** BSCS 3B
**Date:** September 3 2025

## Repository Structure 
### week1_labs/ - Environment setup and Python basics 
- `week1_labs/hello_world.py` - Basic Python introduction
- `week1_labs/basic_calculator.py` - Simple console calculator

### week2_labs/ - Git and Flet GUI development 
- `week2_labs/hello_flet.py` - First Flet GUI application
- `week2_labs/personal_info_gui.py` - Enhanced personal information manager
- `week2_labs/enhanced_calculator.py` - GUI calculator (coming soon)

## Module1_final/ - Module 1 final project 
- `module1_final/` - Final integrated project (TBD)

## Additional coursework

The repository also includes a Week 3 Flet login application with a MySQL connection helper, and a Module 6 weather app configuration that loads environment variables. These exercises need their own database/schema or configuration and dependencies. Use fictional sample data and do not commit credentials or API keys. No complete regression suite or production deployment is claimed.

## Technologies Used
- **Python 3.8+** - Main programming language
- **Flet 0.28.3** - GUI framework for cross-platform applications
- **Git & GitHub** - Version control and collaboration
- **VS Code** - Integrated development environment

## Development Environment
- **Virtual Environment:** cccs106_env
- **Python Packages:** flet==0.28.3
- **Platform:** Windows 11

### Prerequisites
1. Python 3.8+ installed
2. Virtual environment activated: `cccs106_env\Scripts\activate`
3. Flet installed: `pip install flet==0.28.3`

### Running GUI Applications
```cmd
# Navigate to project directory
cd week2_labs

# Run applications
python hello_flet.py
python personal_info_gui.py