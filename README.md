# Genetic Algorithm for Vehicle Routing Problem

This project is a solution to a Vehicle Routing Problem (VRP) using a Genetic Algorithm (GA). The algorithm reads order and distance data from Excel files and uses a GA (with Order Crossover and multiple mutation operators) to find a low cost set of routes that satisfy constraints.

The notebook `deliver.ipynb` contains the full implementation, from data loading to running the algorithm and plotting the results.

## Features

* Data loading for orders and distance matrices from `.xlsx` files.
* Implementation of a Genetic Algorithm for permutation-based problems.
* Operators: Order Crossover (OX), Swap Mutation, Insert Mutation, and 2-Opt.
* A greedy "split" function to build routes from a permutation based on vehicle capacity.
* Plotting of results, including convergence graphs and vehicle load.

Dataset is available at: https://zenodo.org/records/15672291
