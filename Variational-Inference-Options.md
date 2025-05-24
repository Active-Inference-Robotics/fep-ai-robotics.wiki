The best libraries for **variational inference (VI)** depend on your goals (e.g., flexibility, scalability, ease of use). Here are the top libraries, organized by ecosystem:

---

### **1. Pyro (built on PyTorch)**

* **Strengths**: Flexible, supports both stochastic variational inference and amortized inference (e.g., with neural nets).
* **Use if**: You want full control and are comfortable with PyTorch.
* **Key Features**: Easy composition of probabilistic models, supports SVI out-of-the-box.
* **Website**: [https://pyro.ai/](https://pyro.ai)

---

### **2. TensorFlow Probability (TFP)**

* **Strengths**: Integrates well with TensorFlow; good for building deep probabilistic models.
* **Use if**: You work within the TensorFlow ecosystem.
* **Key Features**: Supports reparameterization, automatic differentiation VI, Black-box VI.
* **Website**: [https://www.tensorflow.org/probability](https://www.tensorflow.org/probability)

---

### **3. NumPyro**

* **Strengths**: Lightweight Pyro-like interface using JAX for speed and automatic parallelization.
* **Use if**: You want speed and scalability with JAX.
* **Key Features**: Fast SVI with GPU/TPU support, great for large-scale inference.
* **Website**: [https://num.pyro.ai/](https://num.pyro.ai)

---

### **4. Edward2 (Google)**

* **Strengths**: Research-focused; integrates tightly with TensorFlow and TFP.
* **Use if**: You want fine-grained control for research purposes.
* **Key Features**: Functional probabilistic programming, variational inference as composition.
* **GitHub**: [https://github.com/google/edward2](https://github.com/google/edward2)

---

### **5. Stan**

* **Strengths**: Mature and widely used in statistics; HMC as default, but has ADVI (automatic differentiation VI).
* **Use if**: You prioritize interpretability and are doing Bayesian stats.
* **Key Features**: ADVI for black-box VI; good for simpler models.
* **Website**: [https://mc-stan.org/](https://mc-stan.org)

---

### Honorable Mentions:

* **BlackJAX** (JAX-based inference library; good for custom VI implementations)
* **Bean Machine** (Meta's probabilistic programming language; VI support included)

---

