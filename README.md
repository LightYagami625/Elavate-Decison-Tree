# Heart Disease Classification using Tree-based Models

This project demonstrates the application of tree-based machine learning algorithms—specifically **Decision Trees** and **Random Forests**—to classify heart disease presence based on patient attributes.

The analysis focuses on understanding model interpretability, overfitting, and the performance benefits of ensemble methods.

Source for dataset used here [https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset] 

## Visualization of Decision Tree
![Decision tree](decision_tree_viz.png)

## Analysis & Results

### 1. Decision Tree Visualization
We visualized the decision logic of the model. The tree splits primarily on `cp` (chest pain) and `ca` (number of major vessels) at the top levels, indicating these are strong initial discriminators.

*(See `decision_tree_viz_clean.png` after running the script)*

### 2. Overfitting Analysis
We trained decision trees with depths ranging from 1 to 20.
* **Observation:** Training accuracy hit 100% quickly (memorization), while testing accuracy plateaued around a depth of 3-5.
* **Conclusion:** A simpler tree (max_depth ≈ 3-5) generalizes better than a complex one.

### 3. Model Comparison
We compared a single Decision Tree against a Random Forest (ensemble of 100 trees).

| Model | Accuracy (Test Set) | 5-Fold CV Mean Accuracy |
|-------|---------------------|-------------------------|
| **Decision Tree** | ~73.8% | 77.5% |
| **Random Forest** | **~83.6%** | **82.8%** |

*The Random Forest significantly outperformed the single tree by reducing variance.*

### 4. Fearture importance
![features](feature_importance.png)

#### 5. Depth vs Accuracy
![depth](depth_vs_accuracy.png)

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/heart-disease-trees.git](https://github.com/yourusername/heart-disease-trees.git)
   cd heart-disease-trees
