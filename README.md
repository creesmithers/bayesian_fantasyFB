## Bayesian Fantasy Football Projections

This repository contains my final project for a Bayesian Statistics course as part of my M.S. in Analytics at Georgia Tech.

The goal of the project was to explore whether Bayesian modeling could be used to predict fantasy football quarterback performance from week to week. Instead of producing a single point estimate, the model generates a probability distribution for each player's expected fantasy points, providing a measure of uncertainty alongside the prediction.

What I Used
Python
PyMC
Pandas
NumPy
Matplotlib
Project Overview

The model was built using historical quarterback fantasy scoring data and Bayesian methods to estimate each player's expected performance in future weeks. I experimented with different prior assumptions and likelihood distributions before settling on a Student-t likelihood to better handle the occasional huge fantasy games that can throw off more traditional models.

Predictions were evaluated by checking how often the actual fantasy score fell within the model's predicted credible intervals.

## Notes

This was primarily a learning project focused on understanding Bayesian inference and probabilistic modeling rather than building a production-ready fantasy football predictor. While there are plenty of ways the model could be improved with additional features (matchups, injuries, weather, etc.), it was a great introduction to applying Bayesian methods to a real dataset.
