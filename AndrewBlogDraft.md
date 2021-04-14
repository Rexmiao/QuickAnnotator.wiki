### Introduction 
Here we will provide a brief step-by-step tutorial to demonstrate how QA works to segment objects, in this case tubules. For convenience, we have extracted a few regions of interest from The Cancer Genome Atlas Colon Adenocarcinoma data (TCGA-COAD), which can be downloaded [here](https://portal.gdc.cancer.gov/projects/TCGA-COAD).

### Preparation Steps
##### 1. Download Quick Annotator
Begin by cloning QA from its GitHub URL:
```
   git clone https://github.com/choosehappy/QuickAnnotator.git
```
##### 2. Verify CUDA Version
One can which CUDA version is installed on their system by running on the command line:
```
    nvidia-smi
```
Which shows in the upper right-hand corner the associated CUDA version:
<div align="center">
    <img src="AndrewBlog/GPU_Nvidia_smi.png"/>
</div>

##### 3. Install requirements packages
Depending on the CUDA version installed in your environment (see *README.md* for more information), either install the python dependencies associated with CUDA 10 or CUDA 11:
```
    cd QuickAnnotator
    cd cuda_11 *OR* cd cuda_10
    pip3 install -r requirements.txt
```

##### 4. Download Sample Images
For this tutorial, we’ll be using the provided tubule images available here:
- <a href="AndrewBlog/TubuleSample.zip" download>Tubule Samples</a> 

These images were originally downloaded as Whole Slide Images and divided into smaller tiles. Details could be found [here](https://github.com/choosehappy/QuickAnnotator/wiki/User-Manual#1-divide-whole-slide-images-into-image-tiles) and [here](https://github.com/choosehappy/QuickAnnotator/wiki/Frequently-Asked-Questions#how-to-use-gdc-data-transfer-tool).

##### 5. Modifying configuration file
The configuration file for QA is located here: *QuickAnnotator\config\config.ini*

A few brief points worth discussing are noted below:
- One should pay attention to which *gpuid* is assigned. In our case, default 0 implies that the first available GPU in the system will be used. This parameter is passed directly to Pytorch, so similar attributes apply. (e.g. [here](https://discuss.pytorch.org/t/how-to-change-the-default-device-of-gpu-device-ids-0/1041/21))
```
    [cuda]
    gpuid = 0
```
- You have the option to modify *numepochs, num_epochs_earlystop, num_min_epochs* parameters, which adjust how long the model training takes place for. In general, the defaults are acceptable for small projects, and this tutorial. There are two different processes which take advantage of these properties and are noted in their respective sections: *train_ae* which trains the baseline autoencoder and *train_tl*, which performs supervised transfer learning using user-generated annotations.
```
    [train_ae]
    numepochs = 1000
    num_epochs_earlystop = 100
    num_min_epochs = 300
    numimages = 32
    batchsize = 32 
    patchsize =  ${common:patchsize}
    #-1 implies either 0 for windows, for number of cpus for linux
    numworkers = 0
```
```
    [train_tl]
    numepochs = 1000
    num_epochs_earlystop = 100
    num_min_epochs = 300
    batchsize = 8
    patchsize =  ${common:patchsize}
    edgeweight = 2
    #-1 implies compute from images, default is .5
    pclass_weight = -1
    #-1 implies either 0 for windows, for number of cpus for linux
    numworkers = 0
    fillbatch = True
```
- You may need to change the port which QA runs on, if it is occupied by another process. This is especially common when running QA on a shared server:
````
    [flask]
    debug = False
    port = 5555
    clear_stale_jobs_at_start = True
    log_level = DEBUG
````

More advanced usage could be found on the GitHub Wiki

@https://github.com/choosehappy/QuickAnnotator/wiki.


### Starting QA and Uploading Sample Images
##### 6. Open a command terminal and start QA from the QA directory
```
    python QA.py
``` 
Note: this assumes an installation of QA into the base operating system. Details re- garding environment, or docker, setup can be found: @https://github.com/choosehappy/QuickAnnotator/blob/main/README.md.

##### 7. Open Chrome, and navigate to:
```
    http://localhost:5555
```
Where 5555 is the port number you defined above in the *config.ini* file. 

Note: the protocol should be ***HTTP*** instead of ***HTTPS***.

##### 8. Create a new project, add images to the project
You need to click on *Add Project* button (red arrow) to create a new project in QA:
<div align="center">
    <img src="AndrewBlog/User_Create_Project1.png"/>
</div>

Then, you can click on the Project Name (red circle) and going into the project:
<div align="center">
    <img src="AndrewBlog/User_Create_Project2.png"/>
</div>

You could add the image in *Drop files here or click to upload* (green circle)
<div align="center">
    <img src="AndrewBlog/User_Create_Project3.png"/>
</div>

### Annotation and Training Steps
##### 9. Follow instruction on the page by clicking the buttons in order

Begin by clicking on *Make Patches* (red arrow), when completed *(Re)train Model 0* (yellow arrow) will become enabled, where *(Re)train Model* initialize the [AutoEncoder](https://github.com/choosehappy/QuickAnnotator/wiki/Image-List-Page#retrain-model-0).
<div align="center">
    <img src="AndrewBlog/User_Make_Patches.png"/>
</div>

After the (Re)train Model process is completed, click on *Embed Patches* (blue arrow) followed by *View Embedding* (green arrow), which redirects the user to *Embedding Page*.

##### 10. On the *Embedding Page*, hovering over a dot shows an ROI and clicking on the dot redirects you to annotation page of that ROI
<div align="center">
    <img src="AndrewBlog/User_View_Embed.png"/>
</div>

In this embedding plot, patches of size 256×256 are represented as dots. The color of the dot corresponds from the image which the smaller patch came from. When hovering over a dot, a preview of the patch is shown and subsequently clicking on the dot takes the user to the [annotation page](https://github.com/choosehappy/QuickAnnotator/wiki/Annotation-Page) centered around that patch. A more detailed discussion of how this functionality can help the user to train a robust classifier in a more efficient approach is discussed in the [Best Practice](https://github.com/choosehappy/QuickAnnotator/wiki/Best-Practice) section of the wiki.

##### 11. Make annotation and upload them to training/test set
In a dataset, a training set is implemented to build up a model, while a testing set is to validate the model built. In order to train a deep learning model (Step 12) in QA, the user need to at least annotate 1 training set and 1 testing set. (Preferably at least 1 testing set and 2 training sets)

After making annotation, the you could click on *Upload complete annotation* (red circle) and then select upload this annotation to either *training* (blue arrow) or *testing* (green arrow) dataset.
<div align="center">
    <img src="AndrewBlog/User_Annotate_Add_Train_Test.png"/>
</div>

- Here is an animated example of making annotations and uploading to *testing* set.

<div align="center">
    <img src="AndrewBlog/Tubule_annotation.gif"/>
</div>

The annotations would be saved under the *QuickAnnotator\projects\{project_name}\mask* folder; the annotation ROI would be saved under the *QuickAnnotator\projects\{project_name}\roi_mask* folder.

##### 12. Train a classifier, and then check prediction results when the model is ready
After making annotations and upload them to appropriate dataset, you may click on *Retrain DL From base* (red arrow) to train a new model.

As the blue arrow points, the prediction result is *red*, indicating that the prediction layer is not available since there is no model available.

The Navigation Bar (green rectangle box) consists of function buttons, layer switches, and status indicators. (See details [here](https://github.com/choosehappy/QuickAnnotator/wiki/Annotation-Page#navigation-bar-))

<div align="center">
    <img src="AndrewBlog/User_Check_Prediction.png"/>
</div>

#### 13. Import the DL output, and modify based on that.
When the DL model is ready, you may generate a prediction mask based on your latest deep learning model. Since you only had very limited amount of annotation data, the DL model would not generate perfect result. However, you could select a patch from the image, import the deep learning output, and modify based on the prediction result. This will be faster than making semantic annotations.

<div align="center">
    <img src="AndrewBlog/Tubule_correction.gif"/>
</div>

There are more details about the *Annotation Window*, which could be found [here](https://github.com/choosehappy/QuickAnnotator/wiki/Annotation-Page#annotation-window-).

##### 14. Repeat 10-13.
The essential task of QA is to quickly generate histologic annotations with minial training data and time. This step is to develop a sophisticated enough model to rapidly bootstrap annotations.

For example, in our first round result, the prediction gives good reulsts on the outside boundaries, but unexpected holes in the middle. (red arrows) Hence, the user should focus on the regions where they want to improve when training models.

<div align="center">
    <img src="AndrewBlog/Tubule_Where_to_correct.png"/>
</div>

In this phase, it is very common for users to switch viewing *Original images*, *Annotation layers*, and *Prediction layers*. User could do this by using short cut rather than clicking around on the *Navigation bar*

Users can use these layer switches to decide what to look at on the annotation page. All switches have related short cut keys.
- *Image Information (I)*: the switch for the information box with short cut key *I*.
- *Annotation (Q)*: the switch for *annotation layer* with short cut key *Q*. 
- *Prediction (W)*: the switch for *prediction layer* with short cut key *W*.

##### 15. Largely Accept Predictions.
When the model is trained well enough, the user could start to largely accept prediction result, saving annotation times in magnitudes. As shown in the animation below, the prediction result is ready to upload to training/testing dataset with minimal modification.
<div align="center">
    <img src="AndrewBlog/Tubule_Largely_Accept.gif"/>
</div>

#### 16. Download DL model, output, or annotation files
QA also provides download features so that QA's work could applied on other applications. So you may export the annotation works including annotation masks (blue circle), prediction mask (yellow circle), and trained model (red circle).

<div align="center">
    <img src="AndrewBlog/User_Download_Button.png"/>
</div>