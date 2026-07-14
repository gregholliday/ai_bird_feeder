# Machine Learning

This directory contains all machine-learning assets associated with the AI Bird Feeder project.

The development and production environments are intentionally separated.

## Directory Structure

```text
datasets/
training/
evaluation/
notebooks/
model_registry/
```

## datasets/

Training and evaluation datasets.

Large datasets should not be committed to Git.

## training/

Training scripts and workflows.

Executed primarily on the Fedora development workstation with dual RTX 5060 Ti GPUs.

## evaluation/

Model benchmarking and performance analysis.

Includes:

* Accuracy
* Precision
* Recall
* Latency
* Resource utilization

## notebooks/

Experimental notebooks used during research and development.

These notebooks are not considered production software.

## model_registry/

Approved production models.

Models are:

* Developed
* Trained
* Evaluated
* Validated

before deployment to the production inference server.

## Deployment Workflow

Development Workstation

↓

Training

↓

Evaluation

↓

Validation

↓

Production Inference VM

Only validated models should be deployed to the production inference environment.
