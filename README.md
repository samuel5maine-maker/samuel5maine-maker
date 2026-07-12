## Hi there 👋
# Hi, I'm Sam Schultz (He/Him)

Data Science / CS undergrad at UConn (B.S. 2027, GPA 3.7). I build machine learning systems and write up what I learn from them. I'm working toward ML research, currently most drawn to reinforcement learning and applied ML for medical and health data.

**Right now I'm looking for a research position for Fall 2026** — undergrad RA, independent study, or volunteer. If your lab's work lines up with anything below, I'd be glad to talk.

📫 Samuel.Schultz@uconn.edu · [LinkedIn](https://www.linkedin.com/in/samuel-schultz-86202235b)

---

## Projects

### 🩺 OCT Retinal Disease Classification
Four-way diagnosis of retinal scans (Normal / CNV / DME / Drusen) on the OCT-MNIST dataset, ~109,000 labeled images. I built and compared six designs, from classical stacking and voting ensembles through a wide-and-deep network up to a custom ResNet, and hand-wrote the dimensionality-reduction and preprocessing pipelines (pooling, median filtering, PCA, TruncatedSVD) myself. Best model was the ResNet at **89% accuracy / 89% precision**.
*Python · TensorFlow · scikit-learn. Done for a graduate-level course (BME 6810) as an undergrad.*

### 🎮 Porygon-RL — Deep Reinforcement Learning for Competitive Pokémon
A DQN agent that plays Gen 9 Random Battles on Pokémon Showdown. I built the full MDP from scratch: a 64-dimensional observation embedding, an action mask to kill off illegal moves, layered reward shaping, and a three-phase curriculum that trains the agent against progressively harder opponents. It wins **100% vs. a random opponent and 90% vs. a mixed-policy opponent**. Most of the work was reverse-engineering a sparsely documented library by reading its source.
*Python · Stable-Baselines3 · Gymnasium · poke-env · Node.js.* → [repo](https://github.com/samuel5maine-maker/Porygon-RL)

### 📊 Predicting Diabetes Diagnoses & Student Grades
Two supervised problems taken end to end: binary classification on the Pima Diabetes set and regression on an 8,000-row student dataset. I let cross-validation jointly pick the preprocessing pipeline and the model across linear, kernel, tree, and neural families. SVC hit **0.82 test AUC** on diabetes (and I argued for dropping the threshold to 0.35 for a screening use case); gradient boosting hit **R² = 0.93** on grade prediction.
*Python · scikit-learn.*

---

## Skills
**Languages:** Python · C# · SQL · C · (learning Rust)
**ML / Data:** TensorFlow · scikit-learn · Stable-Baselines3 · Gymnasium · pandas · NumPy · Git

## Relevant Coursework
Machine Learning (A) · Artificial Intelligence (A) · Database Management Systems (A) · Data Structures & OOD (A) · Biomedical ML (A) (grad-level)

---

## Experience
CSE 1010 TA
CSE BEACH Tutor
Current Intern Working in SQLServer DB @ General Dynamics: Bath Iron Works

## Fun Fact
In my free time I like Lifting Weights or Playing Balatro (sometimes both at the same time)
My favorite show is One Piece
If I could pick one place to travel to today it would be Norway 


Happy to explain any of the above in more depth.
