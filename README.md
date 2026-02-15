## Overview

Can a Deep Learning model be used to predict the flow field?
<img width="1105" height="277" alt="image" src="https://github.com/user-attachments/assets/71c343da-4f04-4f14-b56f-1034d1e39045" />

This Kaggle competition focused on data-driven learning for scientific simulations, specifically leveraging U-Net architectures for structured grid-based predictions.

The dataset is constructed from numerical simulation data, requiring participants to develop models that learn spatial mappings between input fields and target fields.

The challenge involves preprocessing (normalization and interpolation), model construction and post-procession


## Description 

<img width="1828" height="820" alt="image" src="https://github.com/user-attachments/assets/d6b9588a-1043-49db-84b1-92645ed5fc3c" />

Participants were given a dataset where the input consists of simulation-based field data, and the goal is to predict the physics field at the next time step. The data required preprocessing using normalisation and interpolation techniques, ensuring consistency in input formats.

The simulation data is presented on a unstructured mesh, participants needed to use interpolation functions to interpolate the data onto a cartesian grid. (UNet loves grid data). The dataset was constructed to follow a paired structure, meaning each input file (physics filed at time step T) corresponds to a labeled target file (physics filed at time step T+1). Participants could leverage U-Net-based architectures, convolutional models, or alternative spatial prediction techniques to achieve the best accuracy.

