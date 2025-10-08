<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/iQCdash_icon128.png" />
Welcome to the imageQC_dash wiki! 

***

It is under construction....<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/warning.png" />

**imageQC_dash** is a Dash application, i.e. a web application with interactive data visualization. imageQC_dash can visualize results from constancy testing generated with automated analysis in imageQC. 

Previously (until imageQCpy v3.2) the dash part was integrated / included in imageQC. From v3.2 it was continued as a standalone application to facilitate running the application on a server independent on running the full imageQC with its graphical userinterface.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/iQCdash_example.png" />

Getting started:

From [Code](https://github.com/EllenWasbo/imageQC_dash) press the Code button and find the link to download the zip in the dropdown menu (or clone the repository if you are familiar with that). 

## Running locally on your computer
You may use the same virtual environment as for imageQCpy.

Change directory to the folder above the folder called src (in the imageQC_dash folder).
```bash
cd <to the folder above folder src>
pip install -e .
```

To start the dashboards and a web-application:
```bash
conda activate viQC
python -m imageQC_dash.imageQC_dash
```
Now the dash application will run on localhost (http://127.0.0.1:8050/) unless otherwise specified in [Dash settings in imageQC](https://github.com/EllenWasbo/imageQCpy/wiki/3-Settings#automation).
The dash application will stop running on this webpage when the cmd-window is closed. As long as the application is running you may refresh the content by refreshing the web-page.

To start the dash application with less input you may create a iQCd.bat file with this content:
```bash
@ECHO OFF
call activate viQC
python -m imageQC_dash.imageQC_dash
```
and write iQCd.bat in cmd-window to run it.

## Running from a computer without imageQC, but access to the config folder
If imageQC_dash is to be run not locally on a computer where imageQCpy is run, you will need to locate the automation templates of imageQC with an .env file. Create an empty txt file called .env in the imageQC_dash folder containing the path to your config folder for imageQC where automation templates are saved:
```bash
IMAGEQC_CONFIG_FOLDER="...your config folder path..."
```

## Running with Minio buckets
.... to be continued....
