# 0.1: Task Overview
Different models are designed for different tasks, so it's essential to understand **which type your task belongs to**.

📍To view the full list of tasks supported by ColabSaprot, please refer to [task_list.md](https://github.com/westlake-repl/SaProtHub/blob/main/task_list.md).

## Task type

Here are the task types and their description, so you can recognize your task type based on your task description and objectives.

**For Classification and Regression prediction task:**

1. Protein-level Classification Task
2. Protein-level Regression Task
3. Residue-level Classification Task
4. Protein-protein Classification Task
5. Protein-protein Regression Task

**For Zero-shot prediciton task:**

1. Mutational effect prediction
2. Inverse folding prediction

## Classification and Regression prediction task

Train a model based on SaProt and use it to make prediction.

| Task Type                          | Task Description                                             | Example                                                      |
| ---------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Protein-level Classification**   | Classify protein sequences.                                  | - Fold Class Prediction<br />- Localization Prediction<br />- Function Prediction |
| **Protein-level Regression**       | Predict the value of some property of a protein sequence.    | - Thermal Stability Prediction<br />- Fluorescence Intensity Prediction <br />- Binding Affinity Prediction |
| **Residue-level Classification**   | Classify the amino acids in a protein sequence.              | - Secondary Structure Prediction<br />- Binding Site Prediction <br />- Active Site Prediction |
| **Protein-protein Classification** | Predict if there is interaction between the two proteins.    | - Protein-Protein Interaction (PPI) Prediction<br />- Interaction Type Classification Disease<br />- Associated Interaction Prediction |
| **Protein-protein Regression**     | Predict the ability of interaction between the two proteins. | - Interaction Strength Prediction<br />- Binding Free Energy Calculation<br />- Interaction Affinity Prediction |

## Zero-shot prediciton task

Directly use SaProt (650M) to make prediction.

| Task Type                        | Task Description                                             | Example                                                      |
| -------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Mutational Effect Prediction** | Predict the mutational effect based on the wild type sequence and mutation information. | - Enzyme Activity Prediction<br />- Virus Fitness Prediction<br />- Driver Mutation Prediction |
| **Inverse Folding Prediction**   | Predict the residue sequence given the structure backbone.   | - Enzyme Function Optimization<br />- Protein Stability Enhancement <br />- Protein Folding Prediction |
