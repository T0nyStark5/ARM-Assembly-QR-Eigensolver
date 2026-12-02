# ARM Assembly-Based QR Eigensolver

An embedded implementation of QR-based eigenvalue computation using ARM assembly on the **ARM Cortex-M4F** processor. The project implements shifted-QR and double-shift QR algorithms, leveraging the hardware floating-point unit for numerical computations, with Python-based debugging and matrix visualization through Keil UVSOCK.

## Overview

The project explores numerical linear algebra at the processor level by implementing QR-based eigensolvers directly in ARM assembly.

The implementation focuses on computing eigenvalues and eigenvectors of small matrices while examining register-level operations, memory usage and numerical convergence on an ARM Cortex-M4F processor.

## Algorithms Implemented

### 1. Shifted QR Algorithm
- Implemented a Givens-rotation-based QR decomposition in ARM assembly.
- Extended the decomposition into a 3×3 shifted-QR eigensolver for matrices with real eigenvalues.
- Used iterative QR transformations to drive sub-diagonal elements towards zero, enabling eigenvalue extraction.
- Performed numerical computations using the Cortex-M4F hardware floating-point unit.

### 2. Double-Shift QR Algorithm
- Extended the eigensolver with a double-shift QR implementation.
- Computes the real Schur form, supporting matrices with complex-conjugate eigenvalue pairs.
- Demonstrates QR-based eigenvalue computation beyond the real-spectrum case.

## ARM Implementation

- **Processor:** ARM Cortex-M4F
- **Implementation:** ARM Assembly
- **Floating-Point Computation:** Hardware FPU
- **Development Environment:** Keil µVision
- **Execution Model:** C functions provide the interface to the assembly routines, while the numerical computations are performed in assembly.

## Python-Based Debugging and Visualization

Developed a Python debugging and visualization framework using **Keil UVSOCK** to inspect the processor's execution during QR iterations.

Key capabilities:
- Connects to the Keil debugging environment through UVSOCK.
- Controls execution and halts at selected assembly breakpoints.
- Reads processor registers and memory during execution.
- Extracts and visualizes intermediate matrices.
- Tracks sub-diagonal elements as they converge towards zero during QR iterations.

## Verification and Testing

Developed a seeded 20-case testbench covering:
- Structured matrix inputs.
- Known-answer test cases.
- Randomly generated matrices.

Validated the computed results against NumPy using:
- **Orthogonality:** Verification of the orthogonal transformations.
- **Similarity:** Verification that QR iterations preserve the matrix's eigenvalues.
- **Eigenpair residuals:** Evaluation of eigenvalue and eigenvector accuracy.

## Tools and Technologies

| Category | Technologies |
|---|---|
| Processor | ARM Cortex-M4F |
| Assembly | ARM Assembly |
| Floating Point | Hardware FPU |
| IDE | Keil µVision |
| Debugging Interface | Keil UVSOCK |
| Programming | C, Python |
| Numerical Validation | NumPy |
| Visualization | Matplotlib |

## Project Scope

This repository focuses exclusively on the embedded ARM assembly implementation of QR-based eigensolvers and its associated debugging and verification framework.
