### Video

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/N5VMBwM_ukQ/0.jpg)](https://www.youtube.com/watch?v=N5VMBwM_ukQ)

### Task type

1. Classification Task
2. Regression Task
3. Amino Acid Classification Task
4. Pair Classification Task
5. Pair Regression Task

### Model

Click <a href="#overview-model">here</a> for detailed information on each model type.

1. Trained by yourself on ColabSaprot
2. Shared by peers on SaprotHub
3. Saved in your local computer
4. Multi-model on SaprotHub

### Dataset

| Data type                       | Interface                          | Input                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Example                                                                                                                                                                                                                |
| ------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Single AA Sequence`          | An input box                       | `sequence`: the amino acid sequence                                                                                                                                                                                                                                                                                                                                                                                                                                              | `sequence`: MEETMKLATM |
| `Single SA Sequence`          | An input box                       | `sequence`: the structure-aware sequence                                                                                                                                                                                                                                                                                                                                                                                                                                         | `sequence`: MdEvEvTvMpKpLpApTaMp |
| `Single UniProt ID`           | An input box                       | `sequence`: the UniProt ID                                                                                                                                                                                                                                                                                                                                                                                                                                                       | `sequence`: O95905 |
| `Single PDB/CIF structure`    | Two input box and an upload button | `type`: Indicate whether the structure file is a real PDB structure or an AlphaFold 2 predicted structure. For AF2 (AlphaFold 2) structures, we will apply pLDDT masking. The value must be either "PDB" or "AF2".<br />`chain`: For real PDB structures, since multiple chains may exist in one .pdb file, it is necessary to specify which chain is used. For AF2 structures, the chain is assumed to be A by default.<br />`structure file`: the .pdb/.cif structure file | `type`: AF2<br />`chain`: A<br />`structure file`: O95905.pdb |
| `Multiple AA Sequences`       | An upload button                   | `file`: the .csv file                                                                                                                                                                                                                                                                                                                                                                                                                                                            | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/prediction/dataset/aa.png?raw=true" height="200" width="700px" align="center">                                                               |
| `Multiple SA Sequences`       | An upload button                   | `file`: the .csv file                                                                                                                                                                                                                                                                                                                                                                                                                                                            | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/prediction/dataset/sa.png?raw=true" height="200" width="700px" align="center">                                                               |
| `Multiple UniProt IDs`        | An upload button                   | `file`: the .csv file                                                                                                                                                                                                                                                                                                                                                                                                                                                            | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/prediction/dataset/uniprot_id.png?raw=true" height="200" width="700px" align="center">                                                       |
| `Multiple PDB/CIF Structures` | Two upload button                  | `file`: a .csv file containing three columns: `Sqeuence`, `type` and `chain`<br />`structure files`: a .zip file containing all the structure files                                                                                                                                                                                                                                                                                                                    | <img src="https://github.com/westlake-repl/SaprotHub/blob/main/Figure/prediction/dataset/pdb.png?raw=true" height="100" width="700px" align="center">                                                              |
| `SaprotHub Dataset`           | An input box                       | `Dataset ID`: SaprotHub Dataset ID                                                                                                                                                                                                                                                                                                                                                                                                                                               | Find more datasets on [SaprotHub](https://huggingface.co/SaProtHub)<br /><img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Huggingface_ID.png?raw=true" height="100" width="700px" align="center"> |

### Instruction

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