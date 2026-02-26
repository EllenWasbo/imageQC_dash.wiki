How to start using imageQC_dash, will depend on how you are planning to run the application:
* [Locally on your computer as .exe](#running-application-as-exe)
* [Locally on your computer as python code](#running-python-code-locally-on-your-computer)
* [On a computer with access for multiple users](#running-from-a-computer-with-access-for-multiple-users)
* [On intranet using MinIO buckets](#running-with-minio-buckets) (not finished)

It is not required that imageQCpy is installed where imageQC_dash is running, but imageQC_dash will need access to the configuration files and result files for imageQCpy. When running on a computer, imageQC_dash will look for the user_preferences.yaml file for imageQCpy to locate the config path, but if not found or you want to override this pointing to another config folder, you will have to specify the config folder path using an [.env file](#specifying-env-file).

## Running application as .exe
Download [exe version](https://www.dropbox.com/scl/fi/he9xqygwh94ak9uxh6noi/imageQC_dash.zip?rlkey=or44gw0pe4aq73vw39rn4nses&st=0tz6pk6s&dl=0) from dropbox. To run the application, locate imageQC_dash.exe. Open cmd.exe, change working directory to the directory with imageQC_dash.exe. Run imageQC_dash. If using an [.env file](#specifying-env-file) this file need to be located in the same directory as imageQC_dash.exe.

## Running python code locally on your computer
From [Code](https://github.com/EllenWasbo/imageQC_dash) press the Code button and find the link to download the zip in the dropdown menu (or clone the repository if you are familiar with that). 

You may use the same virtual environment as for imageQCpy. To get help on how to activate this environment using different software options (cmd.exe, Visual Studio Code, Anaconda, PyCharm), see [imageQC Wiki on Getting started](https://github.com/EllenWasbo/imageQCpy/wiki/1-Getting-started#create-and-activate-a-virtual-environment).

After activating the virtual environment, change directory to the folder above the folder called src (in the imageQC_dash folder).
```bash
cd <to the folder above folder src of imageQC_dash>
pip install -e .
```

To run the web-application (make sure that your virtual environment is activated)
```bash
python -m imageQC_dash.imageQC_dash
```
Now the dash application will run on localhost (http://127.0.0.1:8050/) unless otherwise specified in [Dash settings in imageQC](https://github.com/EllenWasbo/imageQCpy/wiki/3-Settings#automation).
The dash application will stop running on this webpage when the cmd-window is closed. As long as the application is running you may refresh the content by refreshing the web-page.

## Running from a computer with access for multiple users
If imageQC_dash is to be run not locally on a computer where imageQCpy is run, you will need to locate the automation templates of imageQC with an .env file. Create an empty txt file called .env in the imageQC_dash folder containing the path to your config folder for imageQC where automation templates are saved:
```bash
IMAGEQC_CONFIG_FOLDER="...your config folder path..."
```

## Running with MinIO buckets
.... to be continued....

## Specifying .env-file
Create an empty txt file called .env in the imageQC_dash folder (same folder as requirements.txt). Paste this text into the .env file (of course change the path):
```bash
IMAGEQC_CONFIG_FOLDER="...your config folder path..."
```
For testing, if you do not have your own result files yet, you may use test data from [tests/data](https://github.com/EllenWasbo/imageQC_dash/tree/main/tests/data) and specify the config folder there in your .env file. In that case, you will have to open data/config/auto_templates.yaml and search/replace all C:\Users\ellen\Documents\GitHub\imageQC_dash with the local path for your imageQC_dash folder containing tests/data.