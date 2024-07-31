### Mutation Task

- Single-site or Multi-site mutagenesis
- Saturation mutagenesis

### Model

Default model is `Official pretrained SaProt (650M)`.

### Mutation information

Here is the detail about the representation of **mutation information**: <a name="mutation_info"></a>

| mode                    | mutation information   |
| ----------------------- | ---------------------- |
| Single-site mutagenesis | H87Y                   |
| Multi-site mutagenesis  | H87Y:V162M:P179L:P179R |

- For `Single-site mutagenesis`, we use a term like "H87Y" to denote the mutation, where the first letter represents the **original amino acid**, the number in the middle represents the **mutation site** (indexed starting from 1), and the last letter represents the **mutated amino acid**,
- For `Multi-site mutagenesis`, we use a colon ":" to connect each single-site mutations, such as "H87Y:V162M:P179L:P179R".

### Mutation dataset

- For `Saturation mutagenesis`, the mutation dataset is the same as <a href="#instruction-prediction">the dataset used for classification/regression prediction tasks</a>.
- For `Single-site or Multi-site mutagenesis`, **one more information** are required: `mutation`.

| Data type                       | Interface                            | Input                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Example                                                                                                                                                                                                                |
| ------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Single SA Sequence`          | Two input box                        | `sequence`: the structure-aware sequence<br />`mutation`: the mutation information                                                                                                                                                                                                                                                                                                                                                                                                                                        | `sequence`: MdEvEvTvMpKpLpAp<br />`mutation`: M1H:E2L:E3Q:T4A:M5P:K6Y:L7V:A8P |
| `Single UniProt ID`           | Two input box                        | `sequence`: the UniProt ID<br />`mutation`: the mutation information                                                                                                                                                                                                                                                                                                                                                                                                                                                      | `sequence`: O95905<br />`mutation`: H87Y:V162M:P179L |
| `Single PDB/CIF structure`    | Three input box and an upload button | `type`: Indicate whether the structure file is a real PDB structure or an AlphaFold 2 predicted structure. For AF2 (AlphaFold 2) structures, we will apply pLDDT masking. The value must be either "PDB" or "AF2".<br />`chain`: For real PDB structures, since multiple chains may exist in one .pdb file, it is necessary to specify which chain is used. For AF2 structures, the chain is assumed to be A by default.<br />`structure file`: the .pdb/.cif structure file<br />`mutation`: the mutation information | `type`: AF2<br />`chain`: A<br />`structure file`: O95905.pdb<br />`mutation`: H87Y:V162M:P179L |
| `Multiple SA Sequences`       | An upload button                     | `file`: the .csv file containing two columns: `sequence` and `mutation`                                                                                                                                                                                                                                                                                                                                                                                                                                                  | <img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/mutational_effect_prediction/dataset/sa.png?raw=true" height="100" width="700px" align="center"> |
| `Multiple UniProt IDs`        | An upload button                     | `file`: the .csv file containing two columns: `sequence` and `mutation`                                                                                                                                                                                                                                                                                                                                                                                                                                                  | <img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/mutational_effect_prediction/dataset/uniprot_id.png?raw=true" height="100" width="700px" align="center"> |
| `Multiple PDB/CIF Structures` | Two upload button                    | `file`: a .csv file containing four columns: `Sqeuence`, `type`, `chain` and `mutation`<br />`structure files`: a .zip file containing all the structure files                                                                                                                                                                                                                                                                                                                                                   | <img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/mutational_effect_prediction/dataset/pdb.png?raw=true" height="50" width="1000px" align="center"> |

### Instruction

Step 1

Complete the selection of Task Configs.

- `mutation_task` indicates the type of mutation task. You can choose from `Single-site or Multi-site mutagenesis` and `Saturation mutagenesis`.
- `data_type` indicates the kind of data you're using, which determines the dataset file you should upload. You can find more details about the formats for different types of data in the provided <a href="#data_format">instruction</a>.

Step 2

Click the run button to apply the configs.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/mep-1.png?raw=true" height="300" width="800px" align="center">

Step 3

After clicking the "Run" button, additional input boxes and upload button will appear.

For a single sequence, enter the sequence and the mutation information into the corresponding input fields. (Note that for Saturation mutagenesis, you won't see the Mutation input box.)

For multiple sequences, click the upload button to upload your dataset. (Note that for Saturation mutagenesis, you don’t need to provide mutation information in your dataset, which means only `sequence` column is required in the .csv dataset.)

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/mep-2.png?raw=true" height="300" width="800px" align="center">

Step 4

Click the run button to start predicting. Check your results after finishing prediction.

- For a single sequence, the predicted score will be show in the output.
- For multiple sequences, the predicted score will be saved in a .csv file.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/mep-3.png?raw=true" height="300" width="600px" align="center">

![Untitled](https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/mutation-3-3.png?raw=true)

![Untitled](https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/mutation-3-4.png?raw=true)