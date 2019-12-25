# Paper List

## 2019.12.19
* [Multiple Anchor Learning for Visual Object Detection](https://arxiv.org/abs/1912.02252)
    Date: 2019.12.4  
    Topic: **Object Detection**  
    Rating: $\star\star\star$  
    Intro: A new stategy for anchor-object matching and optimization
    Authors&teams: Wei Ke (CMU)  
    Code:  
    Contributions:  
    * Anchor selection: Construct an anchor bag for each gt object according to IoUs. Select top-scored anchors from each bag for learning, and the selection proportion is decreased with iterations.
    * Anchor depression: To avoid choosing sub-optimal anchors, perturb the features of selected anchors to decrease their confidences.


* [Mixture-Model-based Bounding Box Density Estimation for Object Detection](https://arxiv.org/abs/1911.12721)
    Date: 2019.11.28
    Topic: **Object Detection**  
    Rating: $\star\star\star$  
    Intro: A mixture model to capture the distribution of bboxes
    Authors&teams: Jaeyoung Yoo (Seoul National University)  
    Code:  
    Contributions:  
    * Propose a mixture model to capture the distribution of bbox coordinates.
    * Sample RoIs from the mixture model to learning class probability (including background).


* [Distance-IoU Loss: Faster and Better Learning for Bounding Box Regression](https://arxiv.org/abs/1911.08287)
    Date: 2019.11.19  
    Topic: **Object Detection**  
    Rating: $\star\star$  
    Intro: Improvements to IoU and GIoU losses
    Authors&teams: Zhaohui Zheng (Tianjin University)  
    Code: https://github.com/Zzh-tju/DIoU  
    Contributions:  
    * Distance-IoU loss adds normalized distance between two bboxes to IoU loss, which achives faster convergence than IoU and GIoU losses.
    * Complete IoU loss further considers the consistency of aspect ratios for two bboxes.
    * Deployed in NMS, DIoU loss is more robust than original NMS.



## 2019.12.6


## 2019.11.28

* [Bridging the Gap Between Anchor-based and Anchor-free Detection via Adaptive Training Sample Selection](https://arxiv.org/abs/1912.02424)  
    Date: 2019.12.5  
    Topic: **Object Detection**  
    Rating: $\star\star\star$  
    Intro: Difference between anchor-free & anchor-based, new stategy for anchor-to-gt matching  
    Authors&teams: Shifeng Zhang (CASIA)  
    Code: https://github.com/sfzhang15/ATSS  
    Contributions:  
    * Point out the essential difference between anchor-based and anchor-free detection is actually how to define positive and negative training samples.  
    * Propose an Adaptive Training Sample Selection (ATSS) to automatically select positive and negative samples according to statistical characteristics of object.  

    Discussions:  
    * https://www.zhihu.com/question/359595879

    

