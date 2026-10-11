# Project Architecture

## Overview

The Rock, Paper, Scissors project is a console application written in Python.

## Main File

`rock-paper-scissors.py` contains the core game logic, validates the user's choice, and tracks results.

## Game Flow

1. The program selects the computer's choice.
2. The user enters their choice.
3. The program validates the input.
4. The user's and computer's choices are compared.
5. The round result is displayed, and statistics are updated.

## Development and Maintenance

Changes are developed on separate branches. Before merging into `main`, changes are reviewed via a Pull Request.

## Automated Checks

GitHub Actions performs syntax checks on `rock-paper-scissors.py` whenever relevant changes are made to the repository.
