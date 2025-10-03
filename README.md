# Linear Regression from Scratch using NumPy

This project demonstrates a fundamental implementation of simple linear regression from the ground up. This notebook calculates the regression line's slope and intercept manually using the core mathematical formulas and the NumPy library.

## Overview

The primary goal is to find the line of best fit for a given set of data points (X, Y). This line is represented by the equation:

$$y = ax + b$$

Where:
-   `a` is the **slope** of the line.
-   `b` is the **y-intercept**.

### Mathematical Formulas Used

The slope (`a`) and intercept (`b`) are calculated as follows:

-   **Slope (a):**
    $$a = \frac{n\sum xy - (\sum x)(\sum y)}{n\sum x^2 - (\sum x)^2}$$

-   **Intercept (b):**
    $$b = \bar{y} - a\bar{x}$$

Where $\bar{x}$ and $\bar{y}$ are the means of X and Y, respectively.

## Implementation Steps

The notebook follows a clear, step-by-step process:

1.  **Data Generation**: Sample data for `X` and `Y` is created using `np.linspace`.
2.  **Calculation of Summations**: It computes the essential components required for the formulas:
    -   `n` (Number of data points)
    -   $\sum x$ (Sum of all X values)
    -   $\sum y$ (Sum of all Y values)
    -   $\sum x^2$ (Sum of squared X values)
    -   $\sum xy$ (Sum of the product of X and Y)
3.  **Coefficient Calculation**: The values from the previous step are plugged into the formulas to calculate the slope `a` and intercept `b`.
4.  **Prediction**: The calculated `a` and `b` are used to form the final regression equation, which is then applied to the `X` values to generate the predicted `Y_Pred` values.

## Results

Based on the calculations in the notebook, the final regression equation derived is:

$$y = 950.7582 \cdot x - 2373.8956$$

A final DataFrame is presented, showing the original `X` and `Y` values alongside the model's predicted `Y_Pred` values.
<img width="319" height="431" alt="image" src="https://github.com/user-attachments/assets/e7932915-f912-45c4-8b58-ada6df5b24e5" />


## How to Run

1.  **Prerequisites**: Ensure you have Python, NumPy, and Pandas installed.
    ```bash
    pip install numpy pandas jupyterlab
    ```
2.  **Launch the Notebook**: Navigate to the project directory and run:
    ```bash
    jupyter lab "Regression from scratch.ipynb"
    ```
3.  **Execute the Cells**: Run the cells sequentially to see the calculations and results.
