# qpSWIFT: A Sparse Quadratic Programming Solver
Abhishek Pandala, Yanran Ding and Hae-Won Park

## Introduction
This document provides an introduction to qpSWIFT [[1]](https://ieeexplore.ieee.org/abstract/document/8754693), a Real-Time Sparse Quadratic Program Solver. qpSWIFT solves quadratic programs of the following form

> <img src="https://render.githubusercontent.com/render/math?math=\min_x \hspace{5pt}0.5x^\top P x"> + <img src="https://render.githubusercontent.com/render/math?math=c^\top x"><br />
> <img src="https://render.githubusercontent.com/render/math?math=s.t.\hspace{5pt}Ax=b"><br/>
> <img src="https://render.githubusercontent.com/render/math?math=\hspace{20pt}Gx\leq h">

Here, it is assumed that P is a symmetric, positive semi-denite matrix and A is full row-rank. The solver employs Primal-Dual Interior Point method with Mehrotra Predictor corrector steps and Nesterov Todd scaling. For solving the linear system of equations, sparse <img src="https://render.githubusercontent.com/render/math?math=LDL^\top"> factorization is used along with approximate minimum degree (AMD) heuristic to minimize fill-in of the factorizations.

## Features
qpSWIFT has the following features
* Written in ANSI-C
* Fully functional Quadratic Programming solver for embedded applications
* Tested on multiple target architectures
  * x86
  * x86_64
  * ARM
* Support for multiple interfaces
  * C/C++
  * Python
  * Matlab
  * Simulink

## Citing qpSWIFT
If you like qpSWIFT and are using it in your work, please cite the following paper
```
@article{pandala2019qpswift,
title = {qpSWIFT: A Real-Time Sparse Quadratic Program Solver for Robotic Applications},
author = {Pandala, Abhishek Goud and Ding, Yanran and Park, Hae-Won},
journal = {IEEE Robotics and Automation Letters},
volume = {4},
number = {4},
pages = {3355--3362},
year = {2019},
publisher = {IEEE}
}
```

## Copyright, Acknowledgement and, Contact

The code structure of qpSWIFT is heavily inspired by ecos [[2]](https://ieeexplore.ieee.org/abstract/document/6669541). The algorithm details can be found in [[1]](https://ieeexplore.ieee.org/abstract/document/8754693). qpSWIFT is distributed with [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html).

We would like to improve our code in as many aspects as possible, whether it is building new interfaces or improving the existing code base; suggestions are always welcome. Please contact us with your valuable feedback.


<img src="https://github.com/qpSWIFT/qpSWIFT/blob/main/doc/images/nameCard.png" width="1080"/>

