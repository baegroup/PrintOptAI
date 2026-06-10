# PrintOptAI

PrintOptAI is an AI-driven optimization framework for 3D printing process parameters.  
This project aims to improve print quality, process stability, and parameter selection by combining experimental printing data, image analysis, and machine learning-based optimization.

## Overview

3D printing quality is strongly influenced by multiple coupled parameters, including material formulation, extrusion pressure, printing speed, nozzle diameter, layer height, temperature, and environmental conditions.

PrintOptAI provides a research-oriented platform for analyzing printing datasets, predicting printability, and recommending optimized process conditions using data-driven models.

The system is designed for extrusion-based additive manufacturing, including direct ink writing, hydrogel printing, bioink printing, aerogel printing, and other material-based 3D printing processes.

## Key Features

- AI-based optimization of 3D printing parameters
- Data-driven prediction of printability and printing quality
- Analysis of experimental datasets including pressure, speed, nozzle size, and material composition
- Image-based evaluation of printed structures
- Parameter recommendation for stable filament formation
- Modular structure for adding new machine learning models and optimization algorithms

## Target Applications

- Direct ink writing process optimization
- Hydrogel and bioink printability evaluation
- Aerogel and soft material 3D printing
- Defect detection and print quality assessment
- Printing condition recommendation
- Research data management for additive manufacturing experiments

## Repository Structure

```bash
PrintOptAI/
├── data/                 # Experimental printing datasets
├── notebooks/            # Jupyter notebooks for data analysis and model testing
├── src/                  # Main source code
│   ├── preprocessing/    # Data preprocessing modules
│   ├── models/           # Machine learning models
│   ├── optimization/     # Parameter optimization algorithms
│   └── visualization/    # Plotting and result visualization tools
├── examples/             # Example scripts and demo workflows
├── results/              # Model outputs and analyzed results
├── requirements.txt      # Python package dependencies
└── README.md
