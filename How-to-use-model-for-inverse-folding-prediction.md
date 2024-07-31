### Task config

- `method` refers to the prediction method. It could be either `argmax` or `multinomial`.
  - `argmax` selects the amino acid with the highest probability.
  - `multinomial` samples an amino acid from the multinomial distribution.
- `num_samples` refers to the number of output amino acid sequences.

### Model

Default model is `Official pretrained SaProt (650M)`.

### Inverse folding dataset

PDB/CIF file

### After generating the sequence

#### Predict the structure of generated sequence

#### Align proteins using TMalign

### Instruction

Step 1

Click the run button to upload the structure file, which could be in the format of .pdb or .cif file.

Step 2

After clicking the "Run" button, additional input boxes and upload button will appear.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/if-1.png?raw=true" height="300" width="500px" align="center">

Step 3

After uploading the structure file, it will be transformed into AA sequence and structure sequence.

Use '#' to mask some amino acids for prediction.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/if-2.png?raw=true" height="300" width="800px" align="center">

Step 4

Choose the prediction method.

Step 5

Click the run button to make prediction.

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/if-3.png?raw=true" height="300" width="1000px" align="center">

<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Instruction/v1/if-4.png?raw=true" height="300" width="600px" align="center">