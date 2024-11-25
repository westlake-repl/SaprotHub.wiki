# FAQs
## <a name="hyper-parameters">Introduction of training hyper-parameters</a>
- **Batch size**  
Batch size depends on the number of training samples. ``Adaptive`` (default choice) refers to automatic batch size according to your data size.
If your training data set is large enough, you can use 32, 64, 128, 256, ..., otherwise it should be set to 8, 4, 2.

- **Epoch**  
Epoch refers to the number of training iterations. A large value needs more training epochs. You can adjust it to control training duration. <font color="red">Note that the max running time of colab is 12 hours for unsubscribed user or 24 hours for Colab Pro+ user.</font>

- **Learning rate**  
Learning rate affects the convergence speed of the model. We find that ``5.0e-4`` is a good default value for SaProt 650M model and ``1.0e-3`` for SaProt 35M model.

## <a name="GoogleDrive-tutorial">Get your file from Google Drive</a>
### Step 1: Upload the file to Google Drive. Then right click and share your file
![image](https://github.com/user-attachments/assets/9f2f6d1f-b71f-47cd-970a-018e35331391)   

### Step 2: Set file permission
<img width="389" alt="1730970134814" src="https://github.com/user-attachments/assets/d0ab4baf-ee5d-40ee-bd35-2581eb3c8227">

### Step 3: Copy the link and paste it into the box
<img width="389" alt="1730970134814" src="https://github.com/user-attachments/assets/56ba1a2a-b8e0-4223-876a-128d73744a9f">

<img width="389" alt="1730970134814" src="https://github.com/user-attachments/assets/e517acda-023c-454f-aa4c-9524292c01a2">


