# AXI4 UVM Verification Environment

A Universal Verification Methodology (UVM) testbench in SystemVerilog for verifying an **AXI4** slave/memory design (xi4.v and xi_memory.v).

## Architecture
- **DUT:** xi4.v, xi_memory.v
- **Interface & Package:** xi_if.sv, xi_pkg.sv, xi_transaction.sv
- **UVM Components:**
  - xi_sqr.sv — Sequencer
  - xi_seq.sv — Stimulus sequences
  - xi_drv.sv — AXI4 Driver
  - xi_mon.sv — Bus Monitor
  - xi_agn.sv — Active/Passive Agent
  - xi_scb.sv — Scoreboard for transaction checking
  - xi_cov.sv — Functional coverage collector
  - xi_env.sv — Top-level UVM Environment
  - xi_test.sv & xi_top.sv — Test & Top-level testbench

## Running Simulation
Compile and run using QuestaSim / ModelSim with iles.txt and un.do:
`	cl
do run.do
`
"@
    gitignore = "*.wlf
work/
transcript
*.log
*.vcd
"
  }
  'Python-Assignment' = @{
    readme = @"
# Employee, Attendance & Payroll Management System

A modular Object-Oriented Python CLI application for managing employees, tracking attendance, calculating salaries/payroll, and generating persistent reports.

## Modules
- main.py — Interactive CLI entry point
- employee_classes.py — OOP models for employees and roles
- employee_functions.py — Core employee CRUD and search operations
- ttendance_manager.py — Attendance logging and tracking
- salary_manager.py — Payroll computation and deductions/bonuses
- ile_manager.py — JSON persistence (employees.json) and log/report I/O

## Usage
`ash
python main.py
`
"@
    gitignore = "__pycache__/
*.pyc
.venv/
venv/
.env
"
  }
  'Dashboard_samlpe' = @{
    readme = @"
# Interactive Data Dashboard Sample

A standalone interactive web dashboard (Dashboard interactive.html) built with HTML, CSS, and JavaScript for visualizing tabular datasets.

## Usage
Open Dashboard interactive.html directly in any modern web browser.
