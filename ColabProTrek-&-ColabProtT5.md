# Catalog

- 0: Preliminary
  - [0.1: Task Overview](#01-Task-Overview)
  - [0.2: Dataset Overview](#02-Dataset-Overview)
  - [0.3: Model Overview](#03-Model-Overview)
  - [0.4: Contribute to SaprotHub](#04-Contribute-to-SaprotHub)

- 1: Installation
  - [1.1: Switch your runtime type to GPU](#11-Switch-your-runtime-type-to-GPU)

- 2: Train and Share your model
  - [2.1: Train your model](#21-Train-your-model)
  - [2.2: Upload your model](#22-Upload-your-model)

- 3: Use your model to predict
  - [3.1: Classification Regression Prediction](#31-Classification-Regression-Prediction)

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

## Classification and Regression prediction task

Train a model based on SaProt and use it to make prediction.

| Task Type                          | Task Description                                             | Example                                                      |
| ---------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Protein-level Classification**   | Classify protein sequences.                                  | - Fold Class Prediction<br />- Localization Prediction<br />- Function Prediction |
| **Protein-level Regression**       | Predict the value of some property of a protein sequence.    | - Thermal Stability Prediction<br />- Fluorescence Intensity Prediction <br />- Binding Affinity Prediction |
| **Residue-level Classification**   | Classify the amino acids in a protein sequence.              | - Secondary Structure Prediction<br />- Binding Site Prediction <br />- Active Site Prediction |
| **Protein-protein Classification** | Predict if there is interaction between the two proteins.    | - Protein-Protein Interaction (PPI) Prediction<br />- Interaction Type Classification Disease<br />- Associated Interaction Prediction |
| **Protein-protein Regression**     | Predict the ability of interaction between the two proteins. | - Interaction Strength Prediction<br />- Binding Free Energy Calculation<br />- Interaction Affinity Prediction |

# 0.2: Dataset Overview

You can use your private data to train and predict. Below are the various data formats corresponding to different **data types**.

## Data Type

1. Single AA Sequence
2. Single UniProt ID
3. Multiple AA Sequences
4. Multiple UniProt IDs

For tasks that require **two protein sequences as input** (pair classification & pair regression) :

1. A pair of AA Sequences
2. A pair of UniProt IDs
3. Multiple pairs of AA Sequences
4. Multiple pairs of UniProt IDs

# 0.3: Model Overview

## Model type

1. Official pretrained ProTrek or ProtT5
2. Trained by yourself on ColabSaprot
3. Shared by peers on ProTrekHub or ProtT5Hub
4. Saved in your local computer

# 1.1: Switch your runtime type to GPU

## ⚠️**IMPORTANT**⚠️

Before installing SaProt, please **SWITCH YOUR RUNTIME TYPE TO <font color=red>GPU!!!</font>**

<br>

## Current runtime type

You can check the **current runtime type** in <font color=red>**the upper right corner of the page**</font>. 

If the current runtime type is CPU, you need to <font color=red>**switch it to GPU (either the free T4 or the paid A100)**</font> for a better training experience.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Runtime.png?raw=true" height="300" width="400px" align="center">

<br>

## Switch runtime type

**Please follow the steps below to switch the runtime to GPU:**

1. Click the dropdown button
2. Select option "Change runtime type"
3. Select a GPU
4. Click "Save" button
5. <font color=red>Each time you switch the runtime, all code blocks need to be **re-executed**.</font>

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Switch_Runtime.png?raw=true" height="400" width="800px" align="center">

# 2.1: Train your model

## Video

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/r42z1hvYKfw/0.jpg)](https://www.youtube.com/watch?v=r42z1hvYKfw)

## Task type

Click [here](#01-Task-Overview) for detailed information on each task type.

1. Protein-level Classification
2. Protein-level Regression
3. Residue-level Acid Classification
4. Protein-protein Classification
5. Protein-protein Regression

## Base model

Click [here](#03-Model-Overview) for detailed information on each model type.

## Training dataset

### Example Dataset

Example datasets are available in this [folder](https://github.com/westlake-repl/SaprotHub/tree/main/upload_files) and this path `/SaprotHub/upload_files`.

### Dataset Format

Dataset should be a .csv file with three required columns: `sequence`, `label` and `stage`

- The content of column `sequence` depends on your **data type**. See the table
- The content of column `label` depends on your **task type**. See the table
- The column `stage` indicate whether the sample is used for training, validation, or testing. 

#### ⚠️IMPORTANT⚠️: 
- **Ensure your dataset includes samples for all three stages. The values are: `train`, `valid`, `test`.**
- **Due to GPU memory limits, protein sequences used for training (where the `stage` column is `train`) will be truncated to the first 1024 amino acids, while sequences for validation and testing will remain uncut.**

| Data type                     | Interface         | Input                                                        | Example                                                      |
| ----------------------------- | ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `Multiple AA Sequences`       | An upload button  | `file`: the .csv file containing three columns: `sequence`, `label` and `stage`                                        | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/train/dataset/aa.png?raw=true" height="50%" width="50%" align="center"> |
| `Multiple UniProt IDs`        | An upload button  | `file`: the .csv file containing three columns: `sequence`, `label` and `stage`                                        | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/train/dataset/uniprot_id.png?raw=true" height="50%" width="50%" align="center"> |

### Format of comlum `label`

Example of comlum `label` for different task type (the data type in these examples is `Multiple SA sequences`)

| Task type                    | Label                                          | Example                                                      | Description                                                  |
| ---------------------------- | ---------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Protein-level classification | Category index starting from zero              | <img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/train/dataset/label-cls.png?raw=true" height="100%" width="100%" align="center"> | - The task have 2 protein sequence categories: 0, 1.<br />- Each protein sequence has a corresponding category index. |
| Protein-level regression     | Numerical values                               | <img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/train/dataset/label-regr.png?raw=true" height="100%" width="100%" align="center"> | - Each protein sequence has a corresponding numerical label to represent the value of some property. |
| Residue-level classification | A list of category indices for each amino acid | <img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/train/dataset/label-aa_cls.png?raw=true" height="100%" width="100%" align="center"> | - The task have 3 animo acid categories: 0, 1, 2.<br />- Each animo acid has a corresponding category index. |

## Training config

### Regular config

|    Parameter    | Description                                                  |
| --------------- | ------------------------------------------------------------ |
| `batch_size`    | `batch_size` depends on the number of training samples. "Adaptive" (default choice) refers to automatic batch size according to your data size. <br />If your training data set is large enough, you can use 32, 64, 128, 256, ..., others can be set to 8, 4, 2.<br /><font color="red"> **Note that:**</font> You can not use a larger batch size if you use the Colab default T4 GPU. Strongly suggest you subscribe to Colab Pro for an A100 GPU.). |
| `max_epochs`    | `max_epochs`  refers to the maximum number of training iterations. A larger value needs more training time. The best model will be saved after each iteration. You can adjust `max_epochs` to control training duration. <br /><font color="red"> **Note that:**</font> The max running time of colab is 12hrs for unsubscribed user or 24hrs for Colab Pro+ user |
| `learning_rate` | `learning_rate` affects the convergence speed of the model. Through experimentation, we have found that `5.0e-4` is a good default value for base model `Official pretrained SaProt (650M)` and `1.0e-3` for `Official pretrained SaProt (35M)`. |

### Advanced Config

For users with some machine learning background who want to **further customize the training process**, we offer some advanced settings. Simply **expand the code cell** and **modify the values of the variables** to take effect.

| Parameter                 | Description                                                  |
| ------------------------- | ------------------------------------------------------------ |
| `GPU_batch_size`          | The `GPU_batch_size` determines the number of samples in a batch on a single GPU.<br /><font color="red"> **Note that:**</font> You need to modify both  `GPU_batch_size` and `accumulate_grad_batches` simultaneously and the `batch_size` selected in the dropdown menu will be **overridden**. |
| `accumulate_grad_batches` | Due to hardware limitations, we may not be able to use enough samples in a single batch to perform a gradient update for the model. Therefore, we can adjust the `accumulate_grad_batches` parameter, which controls how many batches of samples the model will use for a single gradient update.<br /><font color="red"> **Note that:**</font> You need to modify both  `GPU_batch_size` and `accumulate_grad_batches` simultaneously and the `batch_size` selected in the dropdown menu will be **overridden**. |
| `num_workers`             | `num_workers` specifies the number of threads or processes used for parallel data loading and processing. |
| `seed`                    | The `seed` can control the pseudorandom number sequence.     |
| `r`                       | `r` represents the rank of the low-rank decomposition in LoRA. |
| `lora_dropout`            | `lora_dropout` specifies the dropout rate applied during LoRA training to prevent overfitting. |
| `lora_alpha`              | `lora_alpha` is a scaling factor used to balance the contribution of the low-rank components in LoRA. |


## Interrupt Training to Avoid Overfitting

**After each validation** (default validation interval is half an epoch), the model with the highest performance on the validation set will be automatically saved. 

⚠️Therefore, **avoid interrupting the training before the first validation** (or before the curve plots are generated), as this will prevent the model from being created.

During the training process, if you observe that the current model is at risk of overfitting by looking at the curve, you can interrupt the training at any time. 

After interruption, the program will automatically test the model's generalization performance on the test set.

You can interrupt the training in the following ways:
1. Use the shortcut key: `Command`/`Ctrl` + `M` + `I`
2. In the top menu of the Colab interface, select `Runtime` -> `Interrupt execution`.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/train/tutorial/interrupt.png?raw=true" width="80%" height="80%" align="center">


## Instruction

1. Complete the configs and then click the run button
2. Complete additional input and then click the “Start Trainining” button
3. Monitor the training process by the progress bar and the plots
4. Check test result and save the model

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/train/tutorial/1.png?raw=true" width="70%" height="70%" align="center">

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/train/tutorial/2.png?raw=true" width="70%" height="70%" align="center">















<!--
## Instruction

Step 1

Complete the input and selection of Task Configs

- `task_name` is the name of the training task you're working on.
- `task_objective` describes the goal of your task, like sorting protein sequences into categories or predicting the values of some protein properties.
- `base_model` is the base model you use for training. By default, it's set to the officially pretrained SaProt, but you can use models either retrained (by yourself) by ColabSaprot or shared on [SaprotHub](https://huggingface.co/SaProtHub). For example, you can choose `Trained-by-peers` with your own data if you want to retrain on SaProt models shared by others.  There are a wide range of retrained models available on [SaprotHub](https://huggingface.co/SaProtHub).
- `data_type` indicates the kind of data you're using, which is determined by the dataset file you upload. You can find more details about the formats for different types of data in the provided <a href="#data_format">instruction</a>.

Step 2

Click the run button to apply the configs.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/train-1.png?raw=true" height="300" width="600px" align="center">

Step 3

After clicking the "Run" button, additional input boxes will appear.

Complete the input of additional information and upload files.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/train-2.png?raw=true" height="300" width="400px" align="center">

(Note: Do not click the "Run" button of the next cell before completing the input and upload.)

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/train-3.png?raw=true" height="300" width="300px" align="center">

Step 4

Complete the input of training configs

- `batch_size` depends on the number of training samples. If your training data set is large enough, we recommend using 32, 64,128,256, ..., others can be set to 8, 4, 2. (Note that you can not use a larger batch size if you the Colab default T4 GPU. Strongly suggest you subscribe to Colab Pro for an A100 GPU.)
- `max_epochs` refers to the maximum number of training iterations. A larger value needs more training time. The best model will be saved after each iteration. You can adjust `max_epochs` to control training duration. (Note that the max running time of Colab is 12hrs for unsubscribed user or 24hrs for Colab Pro+ user)
- `learning_rate` affects the convergence speed of the model. Through experimentation, we have found that `5.0e-4` is a good default value for base model `Official pretrained SaProt (650M)` and `1.0e-3` for `Official pretrained SaProt (35M)`.

Step 5

Click the "Run" button to start training.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/train-4.png?raw=true" height="300" width="400px" align="center">

You can monitor the training process by these plots. After training, check the training results and the saved model.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/train-5.png?raw=true" height="300" width="400px" align="center">
-->

# 2.2: Upload your model

You can upload the model to your Huggingface repository and then contribute it to SaprotHub.

## Config

You need to add some description for your model:

- `name`: The name of your model.
- `description`: The description of your model (which task is your model used for).
- `label_meanings`: 
    - For **classification** model, please provide detailed information about the **meanings of all labels**. 
    - For **regression** model, please provide the numerical **range of value**.

## Example

**For classification models:**

| Parameter      | Value                                                        |
| -------------- | ------------------------------------------------------------ |
| name           | Subcellular_Localization                                     |
| description    | This model is used for the Subcellular Localization Classification Task. It takes a protein sequence as input and outputs which of the 10 categories the protein belongs to. |
| label_meanings | Nucleus, Cytoplasm, Extracellular, Mitochondrion, Cell.membrane, Endoplasmic.reticulum, Plastid, Golgi.apparatus, Lysosome/Vacuole, Peroxisome |

**For regression models:**

| Parameter      | Value                                                        |
| -------------- | ------------------------------------------------------------ |
| name           | Thermostability                                              |
| description    | This model is used for the Thermostability Regression Task. It takes a protein sequence as input and outputs the thermostability of the protein. |
| label_meanings | Label corresponds to the protein melting temperature (Tm) normalized using the Min-Max normalization method. |

<br>

**You can also edit the `README.md` to provide more information in the **model card**, such as `Dataset description`, `Performance` and so on.**

## Instruction

1. Click run button, Find your token and Login Huggingface
2. Complete model card config and then click run button to upload
3. Check your model repo

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/upload/tutorial/1.png?raw=true" height="50%" width="50%" align="center">

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/upload/tutorial/2.png?raw=true" height="50%" width="50%" align="center">

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/upload/tutorial/3.png?raw=true" height="50%" width="50%" align="center">

# 3.1: Classification Regression Prediction

## Video

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/N5VMBwM_ukQ/0.jpg)](https://www.youtube.com/watch?v=N5VMBwM_ukQ)

## Task type

Click [here](#01-Task-Overview) for detailed information on each task type.

1. Protein-level Classification
2. Protein-level Regression
3. Residue-level Acid Classification
4. Protein-protein Classification
5. Protein-protein Regression

## Model

Click [here](#03-Model-Overview) for detailed information on each model type.

1. Trained by yourself on ColabSaprot
2. Shared by peers on SaprotHub
3. Saved in your local computer
4. Multi-models on SaprotHub

## Dataset

### Example Dataset

Example datasets are available in this [folder](https://github.com/westlake-repl/SaprotHub/tree/main/upload_files) and this path `/SaprotHub/upload_files`.

### Dataset Format

| Data type                       | Interface                          | Input                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Example                                                                                                                                                                                                                |
| ------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Single AA Sequence`          | An input box                       | `sequence`: the amino acid sequence                                                                                                                                                                                                                                                                                                                                                                                                                                              | `sequence`: MEETMKLATM |
| `Single UniProt ID`           | An input box                       | `sequence`: the UniProt ID                                                                                                                                                                                                                                                                                                                                                                                                                                                       | `sequence`: O95905 |
| `Multiple AA Sequences`       | An upload button                   | `file`: the .csv file containing one column: `sequence`                                                                                                                                                                                                                                                                                                                                                                                                                                                            | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/prediction/dataset/aa.png?raw=true" height="50%" width="50%" align="center">                                                               |
| `Multiple UniProt IDs`        | An upload button                   | `file`: the .csv file containing one column: `sequence`                                                                                                                                                                                                                                                                                                                                                                                                                                                           | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/prediction/dataset/uniprot_id.png?raw=true" height="50%" width="50%" align="center">                                                       |


## Instruction

1. Complete the configs and then click the run button
2. Complete additional input and then click the “Make Prediction” button
3. Check and download prediction result

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/prediction/tutorial/1.png?raw=true" width="90%" height="90%" align="center">



<!--
Step 1

Complete the input and selection of Task Configs, and then

- `task_objective` describes the goal of your task, like sorting protein sequences into categories or predicting the values of some protein properties.
- `use_model_from` depends on whether you want to use a local model or a Huggingface model. If you choose `Shared by peers on SaprotHub`, please enter the Hugging Face model ID in the input box. If you choose `Local Model`, simply select your local model from the options. Additionally, there's a wide range of models available on SaprotHub.
- `data_type` indicates the kind of data you're using, which determines the dataset file you should upload. You can find more details about the formats for different types of data in the provided <a href="#data_format">instruction</a>.

Step 2

Click the run button to apply the configs.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/cls_regr-1.png?raw=true" height="300" width="500px" align="center">

Step 3

After clicking the "Run" button, additional input boxes and upload button will appear.

Complete the input of additional information and upload files.

(Note: Do not click the "Run" button of the next cell before completing the input and upload.)

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/cls_regr-2.png?raw=true" height="300" width="400px" align="center">

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/cls_regr-3.png?raw=true" height="300" width="400px" align="center">

Step 4

Click the run button to start predicting. Check your results after finishing prediction.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/cls_regr-4.png?raw=true" height="300" width="500px" align="center">

-->