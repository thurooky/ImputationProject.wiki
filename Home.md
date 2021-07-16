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