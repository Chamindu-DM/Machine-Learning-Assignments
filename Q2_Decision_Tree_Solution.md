# Decision Tree Construction - Manual Step-by-Step Solution

## Heart Disease Dataset Analysis (UCI Cleveland Dataset)

---

## Dataset Overview

The UCI Heart Disease dataset (Cleveland subset) contains 303 instances with 14 attributes commonly used in heart disease prediction research. The processed Cleveland data file (`processed.cleveland.data`) is used for this analysis.

---

## Part (i): Number of Input Features

The dataset contains **14 attributes total**:
- **13 input features** (attributes used for prediction)
- **1 target attribute** (the class to predict)

### The 13 Input Features:

| # | Attribute | Description | Type |
|---|-----------|-------------|------|
| 1 | age | Age in years | Continuous |
| 2 | sex | Sex (1=male, 0=female) | Binary |
| 3 | cp | Chest pain type (1-4) | Categorical |
| 4 | trestbps | Resting blood pressure (mm Hg) | Continuous |
| 5 | chol | Serum cholesterol (mg/dl) | Continuous |
| 6 | fbs | Fasting blood sugar > 120 mg/dl (1=true, 0=false) | Binary |
| 7 | restecg | Resting ECG results (0-2) | Categorical |
| 8 | thalach | Maximum heart rate achieved | Continuous |
| 9 | exang | Exercise induced angina (1=yes, 0=no) | Binary |
| 10 | oldpeak | ST depression induced by exercise | Continuous |
| 11 | slope | Slope of peak exercise ST segment (1-3) | Categorical |
| 12 | ca | Number of major vessels colored by fluoroscopy (0-3) | Discrete |
| 13 | thal | Thalassemia (3=normal, 6=fixed defect, 7=reversible defect) | Categorical |

---

## Part (ii): Target Attribute

**Target Attribute: `num` (Diagnosis of Heart Disease)**

The target attribute represents the presence or severity of heart disease:
- **Value 0**: < 50% diameter narrowing (NO heart disease)
- **Values 1-4**: > 50% diameter narrowing (PRESENCE of heart disease)

For this exercise, we will simplify to **binary classification**:
- **Class 0**: No heart disease (num = 0)
- **Class 1**: Heart disease present (num ≥ 1)

---

## Part (iii): Feature with Missing Values

After examining the dataset, the features containing missing values are:

1. **`ca` (Number of major vessels)** - Contains `?` for missing values
2. **`thal` (Thalassemia)** - Contains `?` for missing values

In the Cleveland dataset:
- **ca** has **4 missing values**
- **thal** has **2 missing values**

---

## Part (iv): Handling Missing Values

Since decision trees can be sensitive to missing values, we have several strategies to handle them **without removing rows**:

### Strategy Used: **Mode Imputation for Categorical/Discrete Features**

For the `ca` and `thal` features (both categorical/discrete), we will:

1. **Calculate the mode (most frequent value)** from the non-missing values
2. **Replace missing values with the mode**

**Justification:**
- Mode imputation preserves the most common pattern in the data
- It does not significantly alter the distribution of categorical features
- It's simple and interpretable for a manual decision tree construction

### Alternative Methods (for reference):
- **Predictive imputation**: Use other features to predict missing values
- **Create a separate category**: Treat "missing" as a distinct category
- **Weighted branches**: During tree construction, send missing values down all branches proportionally

For our 10-sample subset, if a sample has a missing `ca` or `thal` value, we replace it with the mode from the other samples.

---

## Subset of 10 Randomly Sampled Rows

For manual decision tree construction, we select 10 rows from the dataset, **including at least one with missing values**:

### Selected Samples:

| Row | age | sex | cp | trestbps | chol | fbs | restecg | thalach | exang | oldpeak | slope | ca | thal | class |
|-----|-----|-----|----| ---------|------|-----|---------|---------|-------|---------|-------|-----|------|-------|
| 1 | 63 | 1 | 1 | 145 | 233 | 1 | 2 | 150 | 0 | 2.3 | 3 | 0 | 6 | 0 |
| 2 | 67 | 1 | 4 | 160 | 286 | 0 | 2 | 108 | 1 | 1.5 | 2 | 3 | 3 | 1 |
| 3 | 37 | 1 | 3 | 130 | 250 | 0 | 0 | 187 | 0 | 3.5 | 3 | 0 | 3 | 0 |
| 4 | 41 | 0 | 2 | 130 | 204 | 0 | 2 | 172 | 0 | 1.4 | 1 | 0 | 3 | 0 |
| 5 | 56 | 1 | 2 | 120 | 236 | 0 | 0 | 178 | 0 | 0.8 | 1 | 0 | 3 | 0 |
| 6 | 52 | 1 | 4 | 128 | 204 | 1 | 0 | 156 | 1 | 1.0 | 2 | 0 | **?→3** | 1 |
| 7 | 54 | 1 | 4 | 140 | 239 | 0 | 0 | 160 | 0 | 1.2 | 1 | 0 | 3 | 0 |
| 8 | 62 | 0 | 4 | 140 | 268 | 0 | 2 | 160 | 0 | 3.6 | 3 | 2 | 3 | 1 |
| 9 | 53 | 1 | 4 | 140 | 203 | 1 | 2 | 155 | 1 | 3.1 | 3 | 0 | 7 | 1 |
| 10 | 57 | 1 | 3 | 150 | 168 | 0 | 0 | 174 | 0 | 1.6 | 1 | 0 | 3 | 0 |

**Note**: Row 6 had a missing `thal` value (shown as `?`), which we replaced with the mode value **3** (normal) based on the other samples.

### Class Distribution in Sample:
- **Class 0 (No disease)**: 6 samples
- **Class 1 (Disease)**: 4 samples

---

## Part (v): Entropy of Root Node

The **entropy** measures the impurity or uncertainty in a dataset. For a binary classification:

### Formula:
$$Entropy(S) = -p_0 \log_2(p_0) - p_1 \log_2(p_1)$$

### Calculation:

From our 10 samples:
- p₀ = P(Class 0) = 6/10 = 0.6
- p₁ = P(Class 1) = 4/10 = 0.4

$$Entropy(Root) = -0.6 \times \log_2(0.6) - 0.4 \times \log_2(0.4)$$

$$Entropy(Root) = -0.6 \times (-0.737) - 0.4 \times (-1.322)$$

$$Entropy(Root) = 0.442 + 0.529$$

$$\boxed{Entropy(Root) = 0.971 \text{ bits}}$$

---

## Part (vi): Information Gain for Each Feature

**Information Gain = Entropy(Parent) - Weighted Average Entropy(Children)**

For continuous features, we need to find optimal split points. For simplicity in manual calculation, we'll discretize continuous features using meaningful thresholds.

### Discretization Strategy:
| Feature | Strategy | Threshold/Categories |
|---------|----------|---------------------|
| age | Binary split | ≤55 / >55 |
| sex | Already binary | 0, 1 |
| cp | Use as-is | 1, 2, 3, 4 |
| trestbps | Binary split | ≤130 / >130 |
| chol | Binary split | ≤240 / >240 |
| fbs | Already binary | 0, 1 |
| restecg | Use as-is | 0, 1, 2 |
| thalach | Binary split | ≤150 / >150 |
| exang | Already binary | 0, 1 |
| oldpeak | Binary split | ≤1.5 / >1.5 |
| slope | Use as-is | 1, 2, 3 |
| ca | Use as-is | 0, 1, 2, 3 |
| thal | Use as-is | 3, 6, 7 |

### Detailed Information Gain Calculations:

---

#### **1. Feature: age (≤55 / >55)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| ≤55 | 4 | 1 | 5 |
| >55 | 2 | 3 | 5 |

- E(≤55) = -4/5 × log₂(4/5) - 1/5 × log₂(1/5) = 0.322 + 0.464 = **0.722**
- E(>55) = -2/5 × log₂(2/5) - 3/5 × log₂(3/5) = 0.529 + 0.442 = **0.971**
- Weighted: (5/10)(0.722) + (5/10)(0.971) = **0.847**
- **IG(age) = 0.971 - 0.847 = 0.124**

---

#### **2. Feature: sex (0=female, 1=male)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| 0 (F) | 1 | 1 | 2 |
| 1 (M) | 5 | 3 | 8 |

- E(0) = -1/2 × log₂(1/2) - 1/2 × log₂(1/2) = 0.5 + 0.5 = **1.0**
- E(1) = -5/8 × log₂(5/8) - 3/8 × log₂(3/8) = 0.424 + 0.531 = **0.954**
- Weighted: (2/10)(1.0) + (8/10)(0.954) = **0.963**
- **IG(sex) = 0.971 - 0.963 = 0.008**

---

#### **3. Feature: cp (Chest Pain Type: 1, 2, 3, 4)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| 1 | 1 | 0 | 1 |
| 2 | 2 | 0 | 2 |
| 3 | 2 | 0 | 2 |
| 4 | 1 | 4 | 5 |

- E(1) = 0 (pure)
- E(2) = 0 (pure)
- E(3) = 0 (pure)
- E(4) = -1/5 × log₂(1/5) - 4/5 × log₂(4/5) = 0.464 + 0.322 = **0.722**
- Weighted: (1/10)(0) + (2/10)(0) + (2/10)(0) + (5/10)(0.722) = **0.361**
- **IG(cp) = 0.971 - 0.361 = 0.610**

---

#### **4. Feature: trestbps (≤130 / >130)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| ≤130 | 3 | 1 | 4 |
| >130 | 3 | 3 | 6 |

- E(≤130) = -3/4 × log₂(3/4) - 1/4 × log₂(1/4) = 0.311 + 0.5 = **0.811**
- E(>130) = -3/6 × log₂(3/6) - 3/6 × log₂(3/6) = 0.5 + 0.5 = **1.0**
- Weighted: (4/10)(0.811) + (6/10)(1.0) = **0.924**
- **IG(trestbps) = 0.971 - 0.924 = 0.047**

---

#### **5. Feature: chol (≤240 / >240)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| ≤240 | 5 | 3 | 8 |
| >240 | 1 | 1 | 2 |

- E(≤240) = -5/8 × log₂(5/8) - 3/8 × log₂(3/8) = 0.424 + 0.531 = **0.954**
- E(>240) = -1/2 × log₂(1/2) - 1/2 × log₂(1/2) = 0.5 + 0.5 = **1.0**
- Weighted: (8/10)(0.954) + (2/10)(1.0) = **0.963**
- **IG(chol) = 0.971 - 0.963 = 0.008**

---

#### **6. Feature: fbs (0, 1)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| 0 | 4 | 2 | 6 |
| 1 | 2 | 2 | 4 |

- E(0) = -4/6 × log₂(4/6) - 2/6 × log₂(2/6) = 0.390 + 0.528 = **0.918**
- E(1) = -2/4 × log₂(2/4) - 2/4 × log₂(2/4) = 0.5 + 0.5 = **1.0**
- Weighted: (6/10)(0.918) + (4/10)(1.0) = **0.951**
- **IG(fbs) = 0.971 - 0.951 = 0.020**

---

#### **7. Feature: restecg (0, 1, 2)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| 0 | 3 | 2 | 5 |
| 2 | 3 | 2 | 5 |

(Note: restecg=1 has no samples in our subset)

- E(0) = -3/5 × log₂(3/5) - 2/5 × log₂(2/5) = 0.442 + 0.529 = **0.971**
- E(2) = -3/5 × log₂(3/5) - 2/5 × log₂(2/5) = 0.442 + 0.529 = **0.971**
- Weighted: (5/10)(0.971) + (5/10)(0.971) = **0.971**
- **IG(restecg) = 0.971 - 0.971 = 0.000**

---

#### **8. Feature: thalach (≤150 / >150)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| ≤150 | 1 | 2 | 3 |
| >150 | 5 | 2 | 7 |

- E(≤150) = -1/3 × log₂(1/3) - 2/3 × log₂(2/3) = 0.528 + 0.390 = **0.918**
- E(>150) = -5/7 × log₂(5/7) - 2/7 × log₂(2/7) = 0.365 + 0.516 = **0.863**
- Weighted: (3/10)(0.918) + (7/10)(0.863) = **0.880**
- **IG(thalach) = 0.971 - 0.880 = 0.091**

---

#### **9. Feature: exang (0, 1)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| 0 | 5 | 1 | 6 |
| 1 | 1 | 3 | 4 |

- E(0) = -5/6 × log₂(5/6) - 1/6 × log₂(1/6) = 0.217 + 0.431 = **0.650**
- E(1) = -1/4 × log₂(1/4) - 3/4 × log₂(3/4) = 0.5 + 0.311 = **0.811**
- Weighted: (6/10)(0.650) + (4/10)(0.811) = **0.714**
- **IG(exang) = 0.971 - 0.714 = 0.257**

---

#### **10. Feature: oldpeak (≤1.5 / >1.5)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| ≤1.5 | 4 | 1 | 5 |
| >1.5 | 2 | 3 | 5 |

- E(≤1.5) = -4/5 × log₂(4/5) - 1/5 × log₂(1/5) = 0.322 + 0.464 = **0.722**
- E(>1.5) = -2/5 × log₂(2/5) - 3/5 × log₂(3/5) = 0.529 + 0.442 = **0.971**
- Weighted: (5/10)(0.722) + (5/10)(0.971) = **0.847**
- **IG(oldpeak) = 0.971 - 0.847 = 0.124**

---

#### **11. Feature: slope (1, 2, 3)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| 1 | 4 | 0 | 4 |
| 2 | 0 | 2 | 2 |
| 3 | 2 | 2 | 4 |

- E(1) = 0 (pure)
- E(2) = 0 (pure)
- E(3) = -2/4 × log₂(2/4) - 2/4 × log₂(2/4) = 0.5 + 0.5 = **1.0**
- Weighted: (4/10)(0) + (2/10)(0) + (4/10)(1.0) = **0.400**
- **IG(slope) = 0.971 - 0.400 = 0.571**

---

#### **12. Feature: ca (0, 2, 3)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| 0 | 6 | 2 | 8 |
| 2 | 0 | 1 | 1 |
| 3 | 0 | 1 | 1 |

- E(0) = -6/8 × log₂(6/8) - 2/8 × log₂(2/8) = 0.311 + 0.5 = **0.811**
- E(2) = 0 (pure)
- E(3) = 0 (pure)
- Weighted: (8/10)(0.811) + (1/10)(0) + (1/10)(0) = **0.649**
- **IG(ca) = 0.971 - 0.649 = 0.322**

---

#### **13. Feature: thal (3, 6, 7)**

| Split | Class 0 | Class 1 | Total |
|-------|---------|---------|-------|
| 3 | 6 | 2 | 8 |
| 6 | 0 | 1 | 1 |
| 7 | 0 | 1 | 1 |

- E(3) = -6/8 × log₂(6/8) - 2/8 × log₂(2/8) = 0.311 + 0.5 = **0.811**
- E(6) = 0 (pure)
- E(7) = 0 (pure)
- Weighted: (8/10)(0.811) + (1/10)(0) + (1/10)(0) = **0.649**
- **IG(thal) = 0.971 - 0.649 = 0.322**

---

### Summary of Information Gains:

| Rank | Feature | Information Gain |
|------|---------|-----------------|
| 1 | **cp** | **0.610** ✓ |
| 2 | slope | 0.571 |
| 3 | ca | 0.322 |
| 4 | thal | 0.322 |
| 5 | exang | 0.257 |
| 6 | age | 0.124 |
| 7 | oldpeak | 0.124 |
| 8 | thalach | 0.091 |
| 9 | trestbps | 0.047 |
| 10 | fbs | 0.020 |
| 11 | sex | 0.008 |
| 12 | chol | 0.008 |
| 13 | restecg | 0.000 |

---

## Part (vii): First Split Selection

**The feature with the highest information gain is `cp` (Chest Pain Type) with IG = 0.610**

Therefore, we select **`cp`** as the first splitting feature for the root node.

---

## Part (viii): Recursive Splitting

### First Split: Root Node on `cp`

```
                        Root (10 samples)
                        [6 Class 0, 4 Class 1]
                        Entropy = 0.971
                              |
                    Split on cp (IG=0.610)
         /          |          |            \
      cp=1        cp=2       cp=3          cp=4
    [1,0]        [2,0]      [2,0]        [1,4]
   E=0 ✓        E=0 ✓      E=0 ✓       E=0.722
  Class 0      Class 0    Class 0     (need split)
```

### Leaf Nodes after First Split:
- **cp = 1**: 1 sample, Class 0 → **Leaf: Class 0**
- **cp = 2**: 2 samples, all Class 0 → **Leaf: Class 0**
- **cp = 3**: 2 samples, all Class 0 → **Leaf: Class 0**
- **cp = 4**: 5 samples [1 Class 0, 4 Class 1] → **Needs further splitting**

### Second Split: Node cp=4 (5 samples)

Samples where cp=4:
| Row | age | sex | trestbps | chol | fbs | restecg | thalach | exang | oldpeak | slope | ca | thal | class |
|-----|-----|-----|----------|------|-----|---------|---------|-------|---------|-------|-----|------|-------|
| 2 | 67 | 1 | 160 | 286 | 0 | 2 | 108 | 1 | 1.5 | 2 | 3 | 3 | 1 |
| 6 | 52 | 1 | 128 | 204 | 1 | 0 | 156 | 1 | 1.0 | 2 | 0 | 3 | 1 |
| 7 | 54 | 1 | 140 | 239 | 0 | 0 | 160 | 0 | 1.2 | 1 | 0 | 3 | 0 |
| 8 | 62 | 0 | 140 | 268 | 0 | 2 | 160 | 0 | 3.6 | 3 | 2 | 3 | 1 |
| 9 | 53 | 1 | 140 | 203 | 1 | 2 | 155 | 1 | 3.1 | 3 | 0 | 7 | 1 |

Distribution: [1 Class 0, 4 Class 1], Entropy = 0.722

**Calculating IG for remaining features on this subset:**

Best candidate: **exang** (exercise induced angina)
- exang=0: [1 Class 0, 1 Class 1] → E=1.0
- exang=1: [0 Class 0, 3 Class 1] → E=0 (pure)
- Weighted: (2/5)(1.0) + (3/5)(0) = 0.4
- IG = 0.722 - 0.4 = **0.322**

### Split cp=4 node on exang:

```
                     cp=4 (5 samples)
                     [1 Class 0, 4 Class 1]
                           |
                    Split on exang
                    /              \
              exang=0            exang=1
              [1,1]              [0,3]
             E=1.0             E=0 ✓
          (need split)        Class 1
```

### Third Split: Node (cp=4, exang=0)

Samples: 2 samples [1 Class 0, 1 Class 1]
- Row 7: Class 0
- Row 8: Class 1

Using **slope** to differentiate:
- Row 7: slope=1 → Class 0
- Row 8: slope=3 → Class 1

```
              exang=0 (2 samples)
                    |
            Split on slope
              /         \
          slope=1     slope=3
           [1,0]       [0,1]
          E=0 ✓       E=0 ✓
         Class 0      Class 1
```

---

## Part (ix): Final Decision Tree

```
                                    ┌───────────────────────────┐
                                    │          ROOT             │
                                    │    (10 samples)           │
                                    │   [6 Class 0, 4 Class 1]  │
                                    │      Entropy = 0.971      │
                                    │                           │
                                    │      Split on: cp         │
                                    └───────────────────────────┘
                                               |
                    ┌──────────────┬───────────┴──────────┬────────────────┐
                    │              │                      │                │
                 cp = 1         cp = 2                 cp = 3           cp = 4
                    │              │                      │                │
               ┌────┴────┐    ┌────┴────┐            ┌────┴────┐     ┌─────┴─────┐
               │ LEAF    │    │ LEAF    │            │ LEAF    │     │ 5 samples │
               │ Class 0 │    │ Class 0 │            │ Class 0 │     │ [1,4]     │
               │ (1 sample)   │ (2 samples)          │ (2 samples)   │           │
               └─────────┘    └─────────┘            └─────────┘     │Split:exang│
                                                                      └─────┬─────┘
                                                                            │
                                                               ┌────────────┴────────────┐
                                                               │                         │
                                                           exang = 0                 exang = 1
                                                               │                         │
                                                        ┌──────┴──────┐           ┌──────┴──────┐
                                                        │  2 samples  │           │    LEAF     │
                                                        │    [1,1]    │           │   Class 1   │
                                                        │             │           │ (3 samples) │
                                                        │Split: slope │           └─────────────┘
                                                        └──────┬──────┘
                                                               │
                                                    ┌──────────┴──────────┐
                                                    │                     │
                                                slope = 1             slope = 3
                                                    │                     │
                                             ┌──────┴──────┐       ┌──────┴──────┐
                                             │    LEAF     │       │    LEAF     │
                                             │   Class 0   │       │   Class 1   │
                                             │ (1 sample)  │       │ (1 sample)  │
                                             └─────────────┘       └─────────────┘
```

### Classification Rules Derived from Tree:

1. **IF** cp ∈ {1, 2, 3} **THEN** Class = 0 (No Heart Disease)
2. **IF** cp = 4 **AND** exang = 1 **THEN** Class = 1 (Heart Disease)
3. **IF** cp = 4 **AND** exang = 0 **AND** slope = 1 **THEN** Class = 0 (No Heart Disease)
4. **IF** cp = 4 **AND** exang = 0 **AND** slope = 3 **THEN** Class = 1 (Heart Disease)

---

## Part (x): Strengths and Weaknesses of Decision Trees

### Strengths:

| Strength | Description |
|----------|-------------|
| **Interpretability** | Decision trees are easy to understand and visualize. The if-then rules can be easily explained to non-technical stakeholders. |
| **No Feature Scaling** | Unlike algorithms like SVM or k-NN, decision trees don't require feature normalization or standardization. |
| **Handles Both Types** | Can handle both numerical and categorical data without the need for encoding. |
| **Non-parametric** | Makes no assumptions about the underlying data distribution. |
| **Feature Importance** | Naturally provides feature importance rankings based on information gain or other metrics. |
| **Handles Missing Values** | Some implementations can naturally handle missing values by surrogate splits. |
| **Fast Prediction** | Once trained, predictions are very fast (O(log n) for balanced trees). |

### Weaknesses:

| Weakness | Description |
|----------|-------------|
| **Overfitting** | Decision trees are prone to overfitting, especially when the tree is deep or the dataset is noisy. |
| **Instability** | Small changes in the data can result in completely different tree structures. |
| **Biased with Imbalanced Data** | Performance degrades significantly with imbalanced class distributions. |
| **Cannot Capture Relationships** | Axis-parallel splits cannot capture diagonal decision boundaries or complex relationships between features. |
| **Greedy Algorithm** | ID3/C4.5 use greedy splitting, which may not find the globally optimal tree. |
| **High Variance** | Single decision trees have high variance, leading to different trees with different training samples. |

### Alternative Machine Learning Techniques:

| Alternative | How it Addresses Weaknesses |
|-------------|----------------------------|
| **Random Forest** | Ensemble of decision trees that reduces overfitting and variance through bagging and feature randomization. |
| **Gradient Boosting (XGBoost, LightGBM)** | Sequential ensemble that focuses on correcting errors of previous trees, reducing bias. |
| **Support Vector Machines (SVM)** | Can capture non-linear relationships using kernel functions; less prone to overfitting with proper regularization. |
| **Neural Networks** | Can learn complex, non-linear decision boundaries; handles high-dimensional data well. |
| **Logistic Regression** | Simple, interpretable, and less prone to overfitting; good baseline for binary classification. |
| **k-Nearest Neighbors (k-NN)** | Non-parametric, can capture complex decision boundaries; doesn't require explicit model building. |
| **Naive Bayes** | Fast, simple, handles high-dimensional data; works well with smaller datasets. |

### Recommendation for Heart Disease Dataset:

For this medical diagnosis problem, I would recommend:
1. **Random Forest** - For its robustness and ability to provide probability estimates
2. **Gradient Boosting** - For potentially higher accuracy with proper tuning
3. **Logistic Regression** - As a baseline for interpretability in medical contexts

---

## Summary

This manual decision tree construction exercise demonstrates:

1. The UCI Heart Disease dataset has **13 input features** and **1 target attribute** (num)
2. Features `ca` and `thal` contain **missing values** (represented as `?`)
3. Missing values were handled using **mode imputation**
4. The **root node entropy is 0.971 bits**
5. **Chest Pain Type (cp)** provides the highest information gain (0.610) and is selected for the first split
6. The tree is built recursively until all leaf nodes are pure
7. Decision trees are interpretable but have limitations that can be addressed by ensemble methods

---

*Document prepared for ML Assignment - Decision Tree Analysis*
*Dataset: UCI Heart Disease (Cleveland)*
