## <a name="hyper-parameters">Introduction of training hyper-parameters</a>
- **Batch size**  
Batch size depends on the number of training samples. ``Adaptive`` (default choice) refers to automatic batch size according to your data size.
If your training data set is large enough, you can use 32, 64, 128, 256, ..., otherwise it should be set to 8, 4, 2.

- **Epoch**  
Epoch refers to the number of training iterations. A large value needs more training epochs. You can adjust it to control training duration. <font color="red">Note that the max running time of colab is 12 hours for unsubscribed user or 24 hours for Colab Pro+ user.</font>

- **Learning rate**  
Learning rate affects the convergence speed of the model. We find that ``5.0e-4`` is a good default value for SaProt 650M model and ``1.0e-3`` for SaProt 35M model.