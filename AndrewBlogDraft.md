This is a step by step tutorial to demonstrate how QA works. The user needs to install *python3.6* or greater. We are using a small data set from The Cancer Genome Atlas Colon Adenocarcinoma (TCGA-COAD), which could be found @ https://portal.gdc.cancer.gov/projects/TCGA-COAD. TCGA-COAD data collection is part of a larger effort to build a research community focused on connecting cancer phenotypes to genotypes by providing clinical images matched to subjects from The Cancer Genome Atlas (TCGA). We are providing a step by step tutorial for the user to do colorectal tubules histologic annotation starting from WSI images.

### Preparation Steps
##### 1. Download Quick Annotator
The user could download quick annotator from Git Hub 
```
   git clone https://github.com/choosehappy/QuickAnnotator.git
```
##### 2. Download WSI slides

In order to download WSI slides from TCGA data portal, we recommend users to use *GDC Data Transfer Tool*. The download link could be found [here](https://gdc.cancer.gov/access-data/gdc-data-transfer-tool).
Here is the basic usage tutorial:
```
PS C:\Users\Rexy> gdc-client download -h
usage: gdc-client.exe download [-h] [--debug] [--log-file LOG_FILE]
                               [--color_off] [-t TOKEN_FILE] [-d DIR]
                               [-s server] [--no-segment-md5sums]
                               [--no-file-md5sum] [-n N_PROCESSES]
                               [--http-chunk-size HTTP_CHUNK_SIZE]
                               [--save-interval SAVE_INTERVAL] [-k]
                               [--no-related-files] [--no-annotations]
                               [--no-auto-retry] [--retry-amount RETRY_AMOUNT]
                               [--wait-time WAIT_TIME] [--latest]
                               [--config FILE] [-m MANIFEST]
                               [file_id [file_id ...]]

positional arguments:
  file_id               The GDC UUID of the file(s) to download

optional arguments:
  -h, --help            show this help message and exit
  --debug               Enable debug logging. If a failure occurs, the program
                        will stop.
  --log-file LOG_FILE   Save logs to file. Amount logged affected by --debug
  --color_off           Disable colored output
  -t TOKEN_FILE, --token-file TOKEN_FILE
                        GDC API auth token file
  -d DIR, --dir DIR     Directory to download files to. Defaults to current
                        directory
  -s server, --server server
                        The TCP server address server[:port]
  --no-segment-md5sums  Do not calculate inbound segment md5sums and/or do not
                        verify md5sums on restart
  --no-file-md5sum      Do not verify file md5sum after download
  -n N_PROCESSES, --n-processes N_PROCESSES
                        Number of client connections.
  --http-chunk-size HTTP_CHUNK_SIZE, -c HTTP_CHUNK_SIZE
                        Size in bytes of standard HTTP block size.
  --save-interval SAVE_INTERVAL
                        The number of chunks after which to flush state file.
                        A lower save interval will result in more frequent
                        printout but lower performance.
  -k, --no-verify       Perform insecure SSL connection and transfer
  --no-related-files    Do not download related files.
  --no-annotations      Do not download annotations.
  --no-auto-retry       Ask before retrying to download a file
  --retry-amount RETRY_AMOUNT
                        Number of times to retry a download
  --wait-time WAIT_TIME
                        Amount of seconds to wait before retrying
  --latest              Download latest version of a file if it exists
  --config FILE         Path to INI-type config file
  -m MANIFEST, --manifest MANIFEST
                        GDC download manifest file
```
*Note:* The gdc-client folder should be added to the *PATH* for *Environment Variable*.
Then the user could download the WSi slides from command line. There are two approaches in general:
- The user could initiate the download using the GDC Data Transfer Tool by supplying the -m or --manifest option with a manifest file:
```
    gdc-client download -m  /Users/JohnDoe/Downloads/gdc_manifest_6746fe840d924cf623b4634b5ec6c630bd4c06b5.txt
```
- The user could use GDC Data Transfer Tool also to download one or more individual files using UUID(s) instead of a manifest file:
```
    gdc-client download e5976406-473a-4fbd-8c97-e95187cdc1bd fb3e261b-92ac-4027-b4d9-eb971a92a4c3
```
Usually the user wants to set the *-d DIR* option when downloading.

The user could use the test data set with the following UUID:
```
42839ef5-37cc-468b-94a2-93e69a974f1d
544845fb-680d-45e5-996e-72f6b784dc66
e390e2b2-06de-452c-b8d3-431d4ce6b7f8
c2dc25aa-1fa8-40a3-bf16-e9b12ae942c3
d86dfeff-4bac-4a06-8966-96b4139f3860
```

The user could download TCGA-COAD WSI slides @ https://portal.gdc.cancer.gov/projects/TCGA-COAD. Note: we recommend users to start with diagnostics slides for better training purposes.

##### 3. Divide Whole Slide Images into image tiles
Open *cli* folder and use *extract_tiles_from_wsi_openslide.py* to divide WSI into smaller tiles. Here is a basic usage tutorial.
```
E:\Study\Research\QA\GithubQA\QuickAnnotator\cli>python extract_tiles_from_wsi_openslide.py --help
usage: extract_tiles_from_wsi_openslide.py [-h] [-p PATCHSIZE]
                                           [-l OPENSLIDELEVEL] [-o OUTDIR]
                                           [-b]
                                           [input_pattern [input_pattern ...]]

Convert image and mask into non-overlapping patches

positional arguments:
  input_pattern         Input filename pattern (try: *.png), or txt file
                        containing list of files

optional arguments:
  -h, --help            show this help message and exit
  -p PATCHSIZE, --patchsize PATCHSIZE
                        Patchsize, default 256
  -l OPENSLIDELEVEL, --openslidelevel OPENSLIDELEVEL
                        openslide level to use
  -o OUTDIR, --outdir OUTDIR
                        Target output directory
  -b, --bgremoved       Don't save patches which are considered background,
                        useful for TMAs
```
The user should specify each parameter respectively. A sample command would be 
``` 
    python extract_tiles_from_wsi_openslide.py -l2 -b -p1000 C:\Users\Rexy\Downloads\gdc_download_20201103_102437.202748\544845fb-680d-45e5-996e-72f6b784dc66\TCGA-CM-4746-01Z-00-DX1.c83b9795-bf45-4100-9052-a7e485e0f770.svs
```

<div align="center">
    <img src="AndrewBlog/Tubule_slides_library.png"/>
</div>

This is a sample image tiles divided from a WSI images.

##### 4. Setting configure file
The user would like to set the configuration file, *QuickAnnotator\config\config.ini*
- User should pay attention to the assigned *gpuid*, default 0 standing for the first available GPU in the system.
```
    [cuda]
    gpuid = 0
```
- User could set *numepochs, num_epochs_earlystop, num_min_epochs* parameters, which could be adjusted based how much training the user would like to apply. These set of parameters could be adjusted in two functions: *train_ae*, training auto encoder and *train_tl*, training with annotations.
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
- The user should change the *port* in order to access the QuickAnnotator properly. This is very common when running QuickAnnotator on a server
````
    [flask]
    debug = False
    port = 5555
    clear_stale_jobs_at_start = True
    log_level = DEBUG
````

More advanced usage could be found on the Github @ https://github.com/choosehappy/QuickAnnotator/wiki.

##### 5. Check GPU usage:
User could verify GPU supports with 
```
    nvidia-smi
```
When the cuda is successfully enabled, it should be 
<div align="center">
    <img src="AndrewBlog/GPU_Nvidia_smi.png"/>
</div>

Note: this assumes that the Quick Annotator is installed and ran from local computer. Details about setting up environment could be found @ https://github.com/choosehappy/QuickAnnotator.

### Uploading Steps
##### 6. Open terminal, go to QuickAnnotator's directory
```
    cd quick_annotator
    python QA.py
``` 
Note: this assumes that the Quick Annotator is installed and ran from local computer. Details about setting up environment could be found @ https://github.com/choosehappy/QuickAnnotator.

##### 7. Open Chrome, go to
```
    http://localhost:5555
```
The user could change the port number in the *config.ini* file. 

Note: the schema should be *HTTP* instead of *HTTPS*.
##### 8. Create a new project, add images to the project
<div align="center">
    <img src="AndrewBlog/User_Create_Project.png"/>
</div>

### Annotation and Training Steps
##### 9. Follow instruction on the page: Click on Make Patches(red), (Re)train Model 0(yellow), Embed Patches(blue), View Embedding(green)

The image below shows, make patches successfully completed.
<div align="center">
    <img src="AndrewBlog/User_Make_Patches.png"/>
</div>

The next step is *(Re)train Model* which trains for [AutoEncoder](https://github.com/choosehappy/QuickAnnotator/wiki/Image-List-Page#retrain-model-0). When the *AutoEncoder* is ready, the user will *Embed Patches* and *View Embedding*, which directs the user to *Embedding Page*.

##### 10. Go to *Embedding Page*, hover over a dot, and direct to annotation page to make annotations
Here is a sample usage of using embed table to help direct to annotation regions.

<div align="center">
    <img src="AndrewBlog/User_View_Embed.png"/>
</div>
In the embedding plot, every 256x256 patch is represented in form of a circle dot, different colors indicating groups of patches of different image tiles. When hovering over a dot, a preview of the patch is shown and subsequently clicking on the dot takes the user to the [annotation page](https://github.com/choosehappy/QuickAnnotator/wiki/Annotation-Page) centered around that patch. This practice helps the user to train a robust classifier in a more efficient approach. See more details about [Best Practice](https://github.com/choosehappy/QuickAnnotator/wiki/Best-Practice) to use Quick Annotator (QA) more robustly and efficiently.

##### 11. Make annotation and upload them to training set
<div align="center">
    <img src="AndrewBlog/Tubule_annotation.gif"/>
</div>

The annotations would be saved under the *mask* folder; the annotation ROI would be saved under the *roi_mask* folder.

##### 12. Train a classifier, and then check prediction results when the model is ready
Like the red arrow shows, the user clicks on *Retrain Dl From base* to train a new model.

As the blue arrow points, the prediction result is *red*, indicating that the prediction layer is not available since there is no model available.

see [Navigation Bar](https://github.com/choosehappy/QuickAnnotator/wiki/Annotation-Page#navigation-bar-)

<div align="center">
    <img src="AndrewBlog/User_Check_Prediction.png"/>
</div>

#### 13. Select a patch from the image, import the deep learning output, and modify based on that.
See more details [here](https://github.com/choosehappy/QuickAnnotator/wiki/Annotation-Page#annotation-window-).
<div align="center">
    <img src="AndrewBlog/Tubule_correction.gif"/>
</div>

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
When the model is trained well enough, the user could start to largely accept prediction result, saving annotation times in magnitudes.
<div align="center">
    <img src="AndrewBlog/Tubule_Largely_Accept.gif"/>
</div>

#### 16. Download DL model, output, or annotation files by clicking Download in the top menu bar.
The user could also export their annotations work including masks, prediction, and trained models.
