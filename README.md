# TOPSIS for Pre-trained Text Summarization Models

This project is submitted as part of **Assignment-5 (L3)** for the course **UCS654**.

**Submitted by:**  
Dhruv Sethi (102303785)

---

## 📌 Objective

The objective of this assignment is to identify the **best pre-trained model for Text Summarization** using the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** method.  
Multiple popular transformer-based summarization models are compared across several performance and efficiency criteria.

---

## 🧠 Models Considered

The following pre-trained models were evaluated:

- BART-large-CNN  
- PEGASUS-CNN  
- BART-large-XSUM  
- PEGASUS-XSUM  
- LED-base-16384  
- Long-T5-base  
- DistilBART-CNN  
- mBART-large  
- mT5-large  
- PEGASUS-arXiv  

---

## 📊 Decision Matrix (data.csv)

Each model was evaluated on the following criteria:

| Feature | Description | Type |
|-------|------------|------|
| R-1 | ROUGE-1 score | Benefit (+) |
| R-2 | ROUGE-2 score | Benefit (+) |
| R-L | ROUGE-L score | Benefit (+) |
| Size (MB) | Model size in MB | Cost (-) |
| Params (M) | Number of parameters | Cost (-) |
| MaxTokens | Maximum supported tokens | Benefit (+) |
| Speed (ms) | Inference time | Cost (-) |
| Complexity | Computational complexity | Cost (-) |

---

## ⚖️ Weights and Impacts

**Weights assigned to criteria:**
0.18,0.18,0.14,0.10,0.10,0.10,0.12,0.08

---

**Impacts:**
+,+,+,-,-,+,-,-


Higher importance is given to ROUGE scores as they directly measure summary quality, while model size, inference speed, and complexity are minimized to improve efficiency.

---

## ⚙️ Methodology

TOPSIS is a multi-criteria decision-making technique that ranks alternatives based on their distance from an ideal best and an ideal worst solution.  
The model closest to the ideal solution and farthest from the negative ideal solution is ranked highest.

---

## ▶️ Usage

The TOPSIS analysis was performed using a custom Python package.

**Command used:**

python -m topsis.topsis data.csv 0.18,0.18,0.14,0.10,0.10,0.10,0.12,0.08 +,+,+,-,-,+,-,- result.csv

---

## 📈 Results (result.csv)

The output file `result.csv` contains the **TOPSIS Score** and **Rank** for each model.

- The model with **Rank = 1** is considered the best overall model for text summarization.
- Rankings are based on both performance quality and computational efficiency.

---

## 🏆 Conclusion

Based on the TOPSIS analysis, **PEGASUS-arXiv** achieved the highest rank among the evaluated models.  
It provides an optimal balance between summarization quality (ROUGE scores) and computational efficiency, making it the most suitable choice for text summarization tasks under the given criteria.

---

## 📝 Notes

- All models were evaluated using the same criteria to ensure fairness.
- The decision matrix values are based on reported benchmarks and empirical observations.
- TOPSIS provides a systematic and unbiased way to compare multiple models.

---

## 📄 License

This project is intended for academic use only.
