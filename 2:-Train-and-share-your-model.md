For classification or regression task, you can **train** your model based on SaProt, or **continually train** a SaprotHub model (trained on ColabSaprot)

### Video

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/r42z1hvYKfw/0.jpg)](https://www.youtube.com/watch?v=r42z1hvYKfw)

### Task type

1. Classification Task
2. Regression Task
3. Amino Acid Classification Task
4. Pair Classification Task
5. Pair Regression Task

### Base model

Click <a href="#overview-model">here</a> for detailed information on each model type.

1. Official pretrained SaProt (35M)
2. Official pretrained SaProt (650M)
3. Trained by yourself on ColabSaprot
4. Shared by peers on SaprotHub
5. Saved in your local computer

### Training dataset

Dataset should be a .csv file with three required columns: `sequence`, `label` and `stage`

- The content of column `sequence` depends on your **data type**. See the table
- The content of column `label` depends on your **task type**. See the table
- The column `stage` indicate whether the sample is used for training, validation, or testing. Ensure your dataset includes samples for all three stages. The values are: `train`, `valid`, `test`.

| Data type                       | Interface         | Input                                                                                                                                                         | Example                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Multiple AA Sequences`       | An upload button  | `file`: the .csv file                                                                                                                                       | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/train/dataset/aa.png?raw=true" height="200" width="700px" align="center">                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `Multiple SA Sequences`       | An upload button  | `file`: the .csv file                                                                                                                                       | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/train/dataset/sa.png?raw=true" height="200" width="700px" align="center">                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `Multiple UniProt IDs`        | An upload button  | `file`: the .csv file                                                                                                                                       | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/train/dataset/uniprot_id.png?raw=true" height="250" width="700px" align="center">                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `Multiple PDB/CIF Structures` | Two upload button | `file`: a .csv file containing three columns: `Sqeuence`, `type` and `chain<br />sturcture files`: a .zip file containing all the structure files | `type`: Indicate whether the structure file is a real PDB structure or an AlphaFold 2 predicted structure. For AF2 (AlphaFold 2) structures, we will apply pLDDT masking. The value must be either "PDB" or "AF2".<br />`chain`: For real PDB structures, since multiple chains may exist in one .pdb file, it is necessary to specify which chain is used. For AF2 structures, the chain is assumed to be A by default.<br /><img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/train/dataset/pdb.png?raw=true" height="150" width="700px" align="center"> |
| `SaprotHub Dataset`           | An input box      | `Dataset ID`: SaprotHub Dataset ID                                                                                                                          | Find more datasets on[SaprotHub](https://huggingface.co/SaProtHub)<br /><img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Huggingface_ID.png?raw=true" height="100" width="700px" align="center">                                                                                                                                                                                                                                                                                                                                                                 |

Example of comlum `label` for different task type (the data type in these examples is `Multiple SA sequences`)

| Task type                    | Label                                          | Example                                                      | Description                                                  |
| ---------------------------- | ---------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Protein-level classification | Category index starting from zero              | <img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/train/dataset/label-cls.png?raw=true" height="100" width="700px" align="center"> | - The task have 2 protein sequence categories: 0, 1.<br />- Each protein sequence has a corresponding category index. |
| Protein-level regression     | Numerical values                               | <img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/train/dataset/label-regr.png?raw=true" height="100" width="700px" align="center"> | - Each protein sequence has a corresponding numerical label to represent the value of some property. |
| Residue-level classification | A list of category indices for each amino acid | <img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/train/dataset/label-aa_cls.png?raw=true" height="100" width="700px" align="center"> | - The task have 3 animo acid categories: 0, 1, 2.<br />- Each animo acid has a corresponding category index. |

### Training config

| Training config | Description                                                  |
| --------------- | ------------------------------------------------------------ |
| `batch_size`    | `batch_size` depends on the number of training samples. "Adaptive" (default choice) refers to automatic batch size according to your data size. <br />If your training data set is large enough, you can use 32, 64, 128, 256, ..., others can be set to 8, 4, 2 (Note that you can not use a larger batch size if you use the Colab default T4 GPU. <br /><font color="red"> **Note that:**</font> Strongly suggest you subscribe to Colab Pro for an A100 GPU.). |
| `max_epochs`    | `max_epochs`  refers to the maximum number of training iterations. A larger value needs more training time. The best model will be saved after each iteration. You can adjust `max_epochs` to control training duration. <br /><font color="red"> **Note that:**</font> The max running time of colab is 12hrs for unsubscribed user or 24hrs for Colab Pro+ user |
| `learning_rate` | `learning_rate` affects the convergence speed of the model. Through experimentation, we have found that `5.0e-4` is a good default value for base model `Official pretrained SaProt (650M)` and `1.0e-3` for `Official pretrained SaProt (35M)`. |

<font color="red"> **Note that:**</font> You can expand the code cell to adjust `GPU_batch_size` and `accumulate_grad_batches` to control the number of samples used for each training step. If you do this, the `batch_size` selected in the dropdown menu will be overridden.



### Upload model

You can upload the model to your Huggingface repository and then contribute it to SaprotHub.



You need to add some description for your model:

- `name`: The name of your model.
- `description`: The description of your model (which task is your model used for).
- `label_meanings`: For classification model, please provide detailed information about the meanings of all labels; for regression model, please provide the numerical range of the value.



For example, in a Subcellular Localization Classification Task with 10 categories, label=0 means the protein is located in the Nucleus, label=1 means the protein is located in the Cytoplasm, and so on. The information should be provided as follows:

`Nucleus, Cytoplasm, Extracellular, Mitochondrion, Cell.membrane, Endoplasmic.reticulum, Plastid, Golgi.apparatus, Lysosome/Vacuole, Peroxisome`



You can also edit the model card (readme.md) to provide more information such as `Dataset description`, `Performance` and so on.






### Instruction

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