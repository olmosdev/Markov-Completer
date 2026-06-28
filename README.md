# Markov Completer

### About the Project

This is a lightweight, efficient **Predictive Text Autocomplete Engine** written in native Python using **Second-Order Markov Chains**.

Instead of using heavy Machine Learning frameworks (like PyTorch or TensorFlow) or complex databases, this project leverages native Python data structures (Dictionaries and Lists) to build a character-level probability matrix that suggests word completions in real-time.

This repository was developed strictly for learning and academic exploration. It serves as a hands-on project to demonstrate how classical stochastic models and data structures can solve real-world problems without relying on modern deep learning overhead.

### How It Works

1. **Second-Order Memory:** Unlike a standard Markov chain that only looks at the very last letter, this model looks at the last **two letters** as its current state. This drastically improves accuracy and ensures the generated suffixes actually sound like real words.

2. **Frequency-Based Probability:** The algorithm doesn't waste resources calculating floating-point percentages. It stores transitions inside a dictionary of lists. If a character appears more frequently in the training data, it naturally has more "tickets" to be picked by `random.choice()`.

### Complexity Analysis (Big O)

- **Training Time:** $O(N \times L)$ — Where $N$ is the number of words and $L$ is the average word length. It trains instantly by doing a single linear scan over your dataset.

- **Autocomplete Lookup Time:** $O(1)$ (Constant Time) — Finding the next character takes less than a microsecond because Hash Map lookups (`matrix[current_state]`) and array indexing run in $O(1)$. This completely bypasses the heavy matrix algebra multiplications of traditional models.

- **Memory Footprint:** Very low. It stores data as a *Sparse Matrix* (only keeping tracks of transitions that actually exist), meaning it can comfortably handle thousands of words using only a few megabytes of RAM.

The data used was obtained from the following source: https://www.kaggle.com/datasets/ramiromelo/10000-words where currently (27/06/2026) it has a CC0 license: Public Domain
