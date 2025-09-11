## Paper Info
Name: TransETA: transformer networks for estimated time of arrival with local congestion representation
<br/>Access: [Paper Link](https://link.springer.com/article/10.1007/s10489-023-05139-6)
<br/>Authors: Shu Lin, Yanyan Xu, Shengjian Zhao, Yibing Wang, Jungang Xu
## Literature Review
### TransETA
A deep learning ETA model that uses GCNs in combination with a transformer and deep forest module.

### GCN
Graph Convolutional Networks are used to extract congestion trends by modeling road segments as graph nodes and capturing traffic flow patterns from neighbouring roads.

### Transformer
Uses transformer with multi-head attention for processing dynamic trajectory data, allowing parallel processing and better long-range dependancy resolution when compared to LSTM models.

### Deep Forest
Deep Forest is used for more static features like departure time, driver ID, weather conditions) using tree-based methods.

### Technical Methodologies
From what I picked up in the paper, the authors use Time2Vec encoding (to represent temporal data in a more comprehensive way). They also process static & dynamic data separately to improve performance and resample trajectory data at equal distances as opposed to equal time intervals (to prevent overfitting).

### Results
The authors tested the model on two larger datasets, Chengdu taxi data (9.7M trajectories) and Porto taxi data:
* Chengdu: Improved MAE by 6.19 seconds and MAPE by 2.34% compared to DeepTTE.
* Porto: Improved MAE by 8.73 seconds and MAPE by 3.64% compared to 

### Critique
It is interesting to note that the GCN part of the model had the biggest impact on the performance gains. I do also find it interesting that the authors used a transformer architecture in the model, because it is pretty uncommon in ETA applications, but it reminds me of STGFormer, particularly because they also used GCNs in combination with a transformer, which is also a novel idea in traffic flow prediction, and it ended up making a difference there too. However, I think this implementation also suffers from something similar to STGFormer: it's too complicated and requires too many resources for wide adoption, TransETA more specifically because it needs to be adopted uniquely for different cities due to varying road network layouts/conditions.