## Updated on August 27th, 2021
### Implementation of Emformer

Based on the paper's figure of network architecture, I did an implementation of Enformer and the DilatedNetwork using Pytorch. I found that in our dataset, the impletation models didn't perform well. 

### Results

| n_filters | Adjustment 1 | Adjustment 2 |
| --------- | ------------ | ------------ |
| 32        | 0.5164       | 0.5228       |
| 64        | 0.5277       | 0.5371       |
| 96        | 0.536        | 0.5433       |
| 128       | 0.5385       | 0.5433       |

I notice that in the original network sum operation is used to combine maps in all filters into a single channel. The goodness of this approach is it doesn't introduce any new parameters; But on the other hand, it cannot make full use of the differentiation among the channels. Therefore, I replace the sum operation with a single convolution layer. 

Here is what I have done:

- Adjustment 1: keep dot product before doing convolution

  ![1630109702338](https://github.com/thurooky/ImputationProject/blob/main/others/1630109702338.png)

  

- Adjustment 2: forgo dot product

![1630109371091](https://github.com/thurooky/ImputationProject/blob/main/others/1630109371091.png)

The training logs are shown as follows.

![1630106737550](https://github.com/thurooky/ImputationProject/blob/main/others/1630106737550.png)
![1630106758843](https://github.com/thurooky/ImputationProject/blob/main/others/1630106758843.png)
![1630107638460](https://github.com/thurooky/ImputationProject/blob/main/others/1630107638460.png)

## Updated on August 13th, 2021
### New Trials Comparison

batchsize = 64, lr = 0.002

| Method                        | Corr  |
| ----------------------------- | ----- |
| baseline                      | 0.487 |
| +BN                           | 0.531 |
| +Pooling                      | 0.375 |
| +conv (kernel size = 1)       | 0.510 |
| +conv (kernel size = 3) / +BN | 0.454 |

+BN: BN after each rconv-layer

+Pooling: Change the dot product into some kind of pooling layer

+conv (kernel size = 1): add a size 1 conv1d layer within the rconv block to increase nonlinearity in filters.

+conv (kernel size = 3): for the cell type embedding and the assay embedding: replace the single convolution layer with multiple convolution layers.

## Updated on August 6th, 2021
### Ongoing Training Process

- BatchNormalization is used for every convolution layer with a kernel size of 3x3;
- The original network used a single convolution layer with a big kernel to do the cell type embedding and the assay embedding; I tried to replace the single convolution layer with multiple convolution layers which have size 3 kernel. 
- The number of parameters in our current network is relatively small, which indicates that we can design a more complex network.
- Still haven't found better ways than dot product to connect the two outputs from different branchs;
- Read a few papers on TTS(text to speech), which involves some convolution modules to distract the information in the sequences like CBHG layer. https://github.com/AppleHolic/PytorchSR
- I think maybe the size of the receptive field can help explain the leap between the 8 and 9 convolution layers. The dilation in layer 9 is set to be 256, which is twice the size as layer 8, and this may indicate that there is strong connection within the range of 256 bps.

## Updated on July 23rd, 2021
### Evaluation Results

| Assay_id/Mark | Loss     | Corrs |
| ------------- | -------- | ----- |
| M02/DNase-seq | 16879.48 | 0.676 |
| M03/H2AFZ     | 2178.96  | 0.612 |
| M04/H2AK5ac   | 1305.01  | 0.510 |
| M08/H2BK15ac  | 1436.27  | 0.551 |
| M10/H2BK5ac   | 2322.60  | 0.595 |
| M12/H3K14ac   | 1464.83  | 0.663 |
| M13/H3K18ac   | 1682.96  | 0.649 |
| M16/H3K27ac   | 2464.65  | 0.514 |
| M17/H3K27me3  | 1823.12  | 0.599 |
| M18/H3K36me3  | 1801.93  | 0.504 |
| M20/H3K4me1   | 1681.75  | 0.433 |
| M21/H3K4me2   | 2827.55  | 0.319 |
| M22/H3K4me3   | 3818.18  | 0.467 |
| M24/H3K79me1  | 1586.70  | 0.468 |
| M25/H3K79me2  | 2059.77  | 0.397 |
| M26/H3K9ac    | 3414.52  | 0.494 |
| M29/H3K9me3   | 1568.49  | 0.389 |
| M32/H4K20me1  | 1661.67  | 0.465 |
| M35/H4K91ac   | 2507.69  | 0.611 |

I evaluated one of the trained models on the validation dataset by assays. As the table shows, **M21/H3K4me2**、**M25/H3K79me2** and **M29/H3K9me3** have lower corralation than the others.


## Updated on July 16th, 2021
### Experiment Results

Parameters Setting: learning_rate = 0.002，batch_size = 64 (accelerate the training process)

| Filters | n_layers | Pearson Correlation |
| ------- | -------- | ------------------- |
| 32      | 7        | 0.3669              |
| 32      | 8        | 0.3616              |
| 32      | 9        | 0.4781              |
| 32      | 10       | 0.4961              |
| 32      | 11       | 0.5048              |

![result](https://github.com/thurooky/ImputationProject/blob/main/others/result.jpg)

**model storage path**:   */mnt/data/imputation_yangyuan/models*

**code path**：   */users/yangyuan/oak/proj/train_network.ipynb*

#### Some Queries

**about the training**:

- Performances improve little after the 1st epoch；

**about the computing resourses**:

- I used *'nohup'* and *'tmux'*  to make the computing process continue when I get disconnected, is it OK ?
-  The computation efficiency is not stable.

**about the model**:

- Making use of the general rules across cell types is important.

### Plans
- Try different architectures in order to improve the results.

### To-do List

#### Evaluation Results

Check the results of the validation dataset by assays, in order to find the way to improve the model.

#### Reading Materials

Read some papers to learn different ways of constructing the sequence-based deep learning architecture.

#### Possible new methods

Based on what I will have learned and what we discussed, try different architectures and record the results. 
