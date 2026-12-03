---
layout: post
title: "Concrete Crack Prediction: Resnet18 Fine-tuning"
date: 2019-11-05 08:44:38 -0400
category: advanced-projects
subcategory: advanced-projects
author: dan
image: example_conc.png
short-description: Fine-tuning a computer vision model to identify whether an image of concrete contains cracks.
repo_url: https://github.com/danknyan/concrack
---
**Full Notebook:**
<!-- {% assign file_path = 'assets/concrete_crack_prediction_v2.html' %} -->
{% assign file_path = 'assets/concrete_crack_prediction_v2.html' %} {% include_relative {{file_path}} %}
Crack detection has vital importance for structural health monitoring and inspection. This project contains the attempt to train a resnet18 neural network to detect Cracks and denote the images that contain cracks as positive and images with no cracks as negative. It will display some mislabeled samples for evaluation. 
**Thank you for reading!**
