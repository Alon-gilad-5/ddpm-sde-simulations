# Homework 3 — Score‑Based SDE Simulations (DDPM)

This repository contains simulations and visualizations for stochastic differential equations (SDEs) used in score‑based diffusion models. It includes predictor‑only (reverse SDE / Euler) and predictor–corrector (PC) samplers, trajectory plots, and diagnostic evaluations.

---

## Repository Structure

```
.
├── HW3_318280294.ipynb
├── images/
│   ├── Euler_Reverse_SDE_Sampler.png
│   ├── Predictor_Corrector.png
│   ├── sampling_0.5.png
│   ├── sampling_1.png
│   ├── sampling_2.png
│   ├── sampling_score_model.png
│   ├── traj_reverse_sde.png
│   ├── xt_eval_euler_disc.png
│   └── xt_eval_flow_ode.png
└── README.md
```

> If your actual image extensions are not `.png`, update the links below accordingly.

---

## How to Run

```bash
jupyter lab   # or: jupyter notebook HW3_318280294.ipynb
```

Run the notebook top‑to‑bottom to reproduce the figures.

---

## Results (Figures)

### Samplers
- **Predictor‑Only (Euler / Reverse SDE)**  
  ![Euler Reverse SDE Sampler](images/Euler_Reverse_SDE_Sampler.png)

- **Predictor–Corrector (PC)**  
  ![Predictor Corrector](images/Predictor_Corrector.png)

### Sampling Grids (Qualitative)
- **Noise scale 0.5**  
  ![sampling_0.5](images/sampling_0.5.png)

- **Noise scale 1**  
  ![sampling_1](images/sampling_1.png)

- **Noise scale 2**  
  ![sampling_2](images/sampling_2.png)

### Score Model & Trajectories
- **Score model diagnostic**  
  ![sampling_score_model](images/sampling_score_model.png)

- **Reverse SDE trajectories**  
  ![traj_reverse_sde](images/traj_reverse_sde.png)

### Evaluations
- **x(t) evaluation — Euler discretization**  
  ![xt_eval_euler_disc](images/xt_eval_euler_disc.png)

- **x(t) evaluation — ODE flow**  
  ![xt_eval_flow_ode](images/xt_eval_flow_ode.png)

---

## Reproducibility Notes
- Fix random seeds where applicable for comparable samples.
- Record environment for grading:
  ```bash
  pip freeze > requirements.txt
  ```
- If large datasets are used, avoid committing them; prefer a `data/` folder in `.gitignore`.

---

## License
This repository is for academic coursework. Do not redistribute without permission.
