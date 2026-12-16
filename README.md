# Vehicle Rental Management

A Java console application for managing a small vehicle rental fleet. The project models vehicles, rental plans, inspection and evaluation workflows through object-oriented programming concepts.

## Features

- Associate vehicles with customer rentals
- List vehicles and rental records
- Filter vehicles by availability
- Run evaluation and inspection actions through interfaces
- Track vehicle and rental states with enums
- Remove vehicles marked for maintenance

## Design

The code separates the vehicle hierarchy (`Veiculo`, `Carro`, `Moto`, and `Van`) from rental types (`Aluguel` and its plan variations). Interfaces such as `Avaliavel` and `Inspecionavel` define optional behaviors, while enums represent the current status of vehicles and rentals. The console menu in `PM_PROVA2_M` coordinates these operations using in-memory collections.

## Technology

- Java
- Object-oriented programming: abstraction, inheritance, polymorphism, and interfaces
- Java Collections Framework (`ArrayList`)
- Console input with `Scanner`

## Project structure

The repository contains the application entry point, domain classes for vehicles and rentals, status enums, behavior interfaces, and `TesteSistema.java`. The project uses the `pm_prova2_m` Java package.

## Scope

This is an educational console project. Its records are held in memory and reset when the application restarts; it does not include a database or a graphical interface.
