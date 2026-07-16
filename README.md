# OFAM in Free Fall: Solving Non-Linear Dynamics using Optimal Homotopy Asymptotic Method 🔬✈️

This repository contains a symbolic and numerical implementation in **Wolfram Mathematica** of the **Optimal Fractional/Homotopy Asymptotic Method (OFAM)** (pioneered by Prof. Vasile Marinca) applied to a classic non-linear physical system: **free fall with air resistance**.

Traditional perturbation methods rely heavily on the existence of a "small parameter" ($\epsilon \ll 1$), which severely limits their applicability in real-world engineering and highly non-linear regimes. **OFAM** bypasses this constraint by constructing an optimal homotopy that guarantees fast convergence and provides powerful control over the approximation error through optimal auxiliary constants ($C_i$).

---

## 🎯 The Physical Problem

We model a body in free fall under a quadratic drag force, governed by the non-linear ordinary differential equation (ODE):

$$v'(t) = g - k \cdot v(t)^2$$

With initial condition:
$$v(0) = 0$$

In this sandbox implementation (normalized parameters), the analytical solution is known to be:
$$v(t) = \tanh(t)$$

We use this exact solution to benchmark the accuracy, stability, and convergence rate of the OFAM analytical approximation.

---

## 🛠️ Implementation Highlights in Wolfram Mathematica

This workbook demonstrates a clean-code, rigorous approach to scientific computing and research:

1.  **Operator Definition & Homotopy Construction:** Separating the differential equation into its linear ($L$) and non-linear ($N$) operators.
2.  **Unit & Verification Testing:** Utilizing Wolfram's `VerificationTest` framework to ensure operator consistency, initial boundary conditions, and limit testing.
3.  **Symbolic Integration & Residue Calculation:** Analytical calculation of the residual function $R(C_1, C_2)$ across the domain $[0, 5]$.
4.  **Optimal Constant Optimization:** Using `NMinimize` to find the exact values of the auxiliary control constants ($C_1, C_2$) that minimize the global squared residual error.
5.  **Error Convergence & Visual Benchmarking:** Plotting the analytical OFAM approximation against the exact $\tanh(t)$ curve to visualize the outstanding accuracy of the method even at low-order approximations.

---

## 📈 Results & Visualizations

The solver optimizes the auxiliary constants to drastically reduce the residual error over the temporal domain $t \in [0, 5]$. 

As shown in the benchmark plot below, the analytical approximation obtained via **OFAM** matches the non-linear asymptote ($\tanh(t)$) with extraordinary accuracy. In fact, **the two curves are so perfectly superimposed** that they are virtually indistinguishable visually, demonstrating the immediate convergence of the method even at a low-order approximation.

### 📊 Convergence & Error Analysis

*   **Optimal Auxiliary Constants ($C_1, C_2$):** Retrieved dynamically via numerical minimization (`NMinimize`) of the squared residual function:
    *   $C_1 \approx -1.255$
    *   $C_2 \approx -0.125$
*   **Highly Constrained Residual Error:** The global squared residual error is minimized to an order of **$\approx 0.088$** over the entire domain $t \in [0, 5]$, ensuring an exceptionally tight physical approximation without requiring high-order perturbational expansions.

### 🖼️ Benchmark Plot

Here is the comparison between the exact analytical solution ($\tanh(t)$) and the optimized OFAM fractional approximation:

![OFAM vs Analytical Solution](./images/comparation.png)

---

## 🚀 How to Run the Notebook

1.  Ensure you have **Wolfram Mathematica** (v12+ recommended) or the free **Wolfram Player** installed.
2.  Clone this repository:
    ```bash
    git clone [https://github.com/josealuna/ofam-free-fall.git](https://github.com/josealuna/ofam-free-fall.git)
    ```
3.  Open the `.nb` file and run all cells (`Ctrl + Shift + Enter` or `Evaluation -> Evaluate Notebook`).

---

## 🔬 Author & Philosophy

Developed by **Jose Antonio Luna** — Physicist, Software Strategist, and Technical L&D Consultant.

I believe in digging deeper into established mathematical problems to find more elegant, robust, and efficient analytical solutions. This project showcases how combining high-rigor physics with clean-code testing workflows yields highly optimized scientific tools.

*   💼 [LinkedIn Profile](https://www.linkedin.com/in/jose-antonio-luna-perez/)
*   🌐 Explore my other projects on [GitHub](https://github.com/josealuna)
