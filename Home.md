# DICE

## Training1

![training image](https://github.com/zhouyuegithub/pictures-seg-baseline/blob/master/training-image.png)

| epoch  | Training  | Testing  |
--- | --- | ---
| 100  |  0.6671  |  0.6398  |  
| 300  |  0.7790  |  0.6368  |
| 600  |  0.8664  |  0.5715  |
| 800  |  0.8744  |  0.6539  |
| 1000 |  0.8802  |  0.6207  |
| 1300 |  0.8891  |  0.6268  |



## Training2

![training image](https://github.com/zhouyuegithub/pictures-seg-baseline/blob/master/training-image3.png)

| epoch  | Training  | Testing  |
--- | --- | ---
| 100  |  0.8023  |  0.6700  |  
| 200  |  0.8575  |  0.6895  |
| 300  |  0.8775  |  0.6853  |

## Train and test in ROI 5 fold cross
### average result
 | epoch  | Training  | Testing  |
--- | --- | ---
| 1200  |  0.9905  |  0.6973  |  
| 1000  |  0.9883  |  0.7071  |
| 800   |  0.9742  |  0.6823  |

 | epoch  | Training m |Training b |Testing  m|Testing b|
--- | --- | --- | --- | --- |
| 1200  |  0.9902| 0.9913  |  0.7010  |  0.6942  |
| 1000  |  0.9879  |  0.9891  | 0.7070 |  0.7136 |
| 800   |  0.9724  |  0.9781  | 0.6837 | 0.6863 |

### each fold result of epoch 1000

 | fold  | Training  | Testing  |
--- | --- | ---
| 1  |  0.9884  |  0.7704  |  
| 2  |  0.9891  |  0.6600  |
| 3  |  0.9907  |  0.6999  |
| 4  |  0.9892  |  0.6796  |
| 5  |  0.9841  |  0.7254  |
| average  |  0.9883  |  0.7071  |

 | fold  | Training m |Training b |Testing  m|Testing b|
--- | --- | --- | --- | --- |
| 1  |  0.9879| 0.9896  |  0.7862  |  0.7444  |
| 2  |  0.9888  |  0.9898  | 0.6270 |  0.7753 |
| 3  |  0.9907  |  0.9908  | 0.7366 | 0.6007 |
| 4  |  0.9889  |  0.9899  | 0.6684 | 0.7044 |
| 5  |  0.9835  |  0.9858  | 0.7167 | 0.7432 |
## Train and test in ROI 5 fold cross random small some big tumor from 0 to 11
### each fold result of epoch 1000

 | fold  | Training  | Testing  |
--- | --- | ---
| 1  |  0.9607  |  0.7965  |  
| 2  |  0.9555  |  0.6825  | 
| 3  |  0.9541  |  0.7481  |
| 4  |  0.9531  |  0.6943  | 
| 5  |  0.9504  |  0.7701  | 
| average  |  0.9547  |  0.7387  |

 | fold  | Training m |Training b |Testing  m|Testing b|
--- | --- | --- | --- | --- |
| 1  |  0.9657| 0.9566  |  0.8050  |  0.7824  |
| 2  |  0.9512| 0.9645  |  0.8475  |  0.8048  |
| 3  | 0.9497 | 0.9640  |  0.7646  |  0.7040  |
| 4  |0.9487  |0.9635   |  0.6798  |  0.7260  |
| 5  | 0.9461 | 0.9606  |  0.7625  |  0.7861  |

## classification reuslt
 | fold1/epoch1200  | Recall malignant |Recall benign |Precision  malignant |Precision benign| ACC |
--- | --- | --- | --- | --- | --- |
| Focal Loss+Data Augmentation |  0.9565 | 0.0714  |  0.6283  |  0.4975  | 0.6216  |
| Focal Loss | 0.9565| 0.2857 | 0.6873  | 0.7984  | 0.7027  |
| Cross Entropy Loss + Data Augmentation  | 0.9565 | 0.0714  |  0.6283  |  0.4975  | 0.6216  |
| Cross Entropy Loss  | 0.7391 | 0.3571  |  0.6536  |  0.4541  |  0.5946 |
| Cross Entropy Loss + Segmentation | 0.8695| 0.2143 |0.6450   | 0.4992  |  0.6216 |
|Cross Entropy Loss + Segmentation | 0.7696 | 0.7773 | 0.7305 | | |
|Segmentation | 0.7300 | 0.7579 | 0.6841 | | |

 | fold1/epoch1200  | Recall malignant |Recall benign |Precision  malignant |Precision benign| Dice |Dice malignant |Dice benign|
--- | --- | --- | --- | --- | --- | --- | --- |
| Cross Entropy Loss  | 0.7391 | 0.3571  |  0.6536  |  0.4541  |  0.5946 | | | |
| Cross Entropy Loss + Segmentation | 0.8695| 0.2143 |0.6450   | 0.4992  |  0.6216 | 0.7696 | 0.7773 | 0.7305 |
|Segmentation | | | | | 0.7300 | 0.7579 | 0.6841 | 

| focal loss unifrom big map |  0.9565 | 0.0714  |  0.6283  |  0.4975  | 0.6216  |
| focal loss  big map(1000)| 0.9565| 0.2857 | 0.6873  | 0.7984  | 0.7027  |
| Cross Entropy uniform big map  | 0.9565 | 0.0714  |  0.6283  |  0.4975  | 0.6216  |
| Cross Entropy small map  | 0.7391 | 0.3571  |  0.6536  |  0.4541  |  0.5946 |


| Cross Entropy big map| |  |   |   |   |
| Cross Entropy uniform small map  | |  |   |   |   |