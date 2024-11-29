# Introduction of options

## What is model training?

<img src=https://github.com/user-attachments/assets/61437191-9add-46d6-bd7f-edbcbe63e6dd width=60% />

In simple terms, model training in deep learning is like teaching a computer how to recognize patterns in data. Just like how you learn from examples, a deep learning model learns from lots of protein data.

During training, the model looks at many protein examples and adjusts itself to get better at predicting things like protein structure or function. It keeps practicing with the data until it gets really good at making accurate predictions.

This process involves showing the model examples, letting it make guesses, and then correcting its mistakes so it improves over time. The goal is for the model to become skilled at understanding and interpreting protein data.

## What is "using existing models to make prediction"?

<img src=https://github.com/user-attachments/assets/2b9f871f-b386-444e-8768-eab30a75d557 width=60% />

"Using existing models to make predictions" is like using a ready-made tool that has already learned a lot about proteins.

Imagine you have a magical microscope that can look at a protein and tell you what it does or how it behaves. You just show the microscope the protein, and it gives you useful information based on what it has seen before.

In the same way, using existing models in deep learning means taking a model that has already learned from lots of protein data and using it to predict things about new proteins without starting the learning process all over again. It's like borrowing the knowledge of a well-trained assistant to quickly understand and analyze new protein information.

# <a name="hyper-parameters">Introduction of training hyper-parameters</a>
- **Batch size**  
Batch size depends on the number of training samples. ``Adaptive`` (default choice) refers to automatic batch size according to your data size.
If your training data set is large enough, you can use 32, 64, 128, 256, ..., otherwise it should be set to 8, 4, 2.

- **Epoch**  
Epoch refers to the number of training iterations. A large value needs more training epochs. You can adjust it to control training duration. <font color="red">Note that the max running time of colab is 12 hours for unsubscribed user or 24 hours for Colab Pro+ user.</font>

- **Learning rate**  
Learning rate affects the convergence speed of the model. We find that ``5.0e-4`` is a good default value for SaProt 650M model and ``1.0e-3`` for SaProt 35M model.

# <a name="GoogleDrive-tutorial">Get your file from Google Drive</a>
## Step 1: Upload the file to Google Drive. Then right click and share your file
![image](https://github.com/user-attachments/assets/9f2f6d1f-b71f-47cd-970a-018e35331391)   

## Step 2: Set file permission
<img width="389" alt="1730970134814" src="https://github.com/user-attachments/assets/d0ab4baf-ee5d-40ee-bd35-2581eb3c8227">

## Step 3: Copy the link and paste it into the box
<img width="389" alt="1730970134814" src="https://github.com/user-attachments/assets/56ba1a2a-b8e0-4223-876a-128d73744a9f">

<img width="389" alt="1730970134814" src="https://github.com/user-attachments/assets/e517acda-023c-454f-aa4c-9524292c01a2">

# How to avoid losing connection during long-time training

You may lose connection if your web page remains inactive for a while (even during training). To avoid this problem, you can manually add controls to the web console. It will then simulate human operations to keep the page active. The method is from [here](https://blog.csdn.net/jinniulema/article/details/128994223). Please note that due to Colab's time limit your session will be disconnected when the maximum time limit is reached (12 hours).

## Step 1: Press ``F12`` or ``Ctrl + Shift + i`` to open the console
![image](https://github.com/user-attachments/assets/4ea27bfa-7537-4cf3-915c-404cce706465)

## Step 2: Copy the code below and paste it into the console. Then press ``Enter`` to run
```
function ConnectButton(){
    console.log("Connect pushed"); 
    document.querySelector("#top-toolbar > colab-connect-button").shadowRoot.querySelector("#connect").click() 
}
setInterval(ConnectButton,60000);
```
![image](https://github.com/user-attachments/assets/3626e539-85e1-4a24-ad6f-857317f5c5b3)

If you encounter this warning, you should first type ``allow pasting`` into the console and press ``Enter`` to allow your broswer to paste.

![image](https://github.com/user-attachments/assets/5e35cf28-bbdd-4998-919b-cfeecc46e5bc)

Finally, you will get a number and please record this number. It will be used to terminate above program when your training is done.

![image](https://github.com/user-attachments/assets/fa391653-a7b4-488f-838e-3133db204390)

## Step 3: When your training is done, terminate above program. Please Copy the code below and paste it into the console. Then press ``Enter`` to run
```
clearInterval(recorded_number) // Replace the number with your recorded number
```
![image](https://github.com/user-attachments/assets/dc192b47-df1b-4b76-bf93-ef400258923b)

# A simple way to handle unexpected issues

## Step 1: Open the session list
![image](https://github.com/user-attachments/assets/b7adc178-6097-4db7-8801-cd4c1b6f4446)

## Step 2: Delete you session
![image](https://github.com/user-attachments/assets/9411acde-d7a9-438a-a65c-ee6cb7b36868)

## Step 3: Follow below steps to switch to GPU. Then click the run button <img src='https://github.com/westlake-repl/SaProtHub/blob/dev/Figure/run_button.png?raw=true' height='25px' width='25px' align='center'> to run ColabSaprot
<img src="https://github.com/westlake-repl/SaProtHub/blob/main/Figure/Switch_Runtime.png?raw=true" height="400" width="800px" align="center">

