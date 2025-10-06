Welcome to the imageQC_dash wiki! It is under construction....

Getting started:

From [Code](https://github.com/EllenWasbo/imageQC_dash) press the Code button and find the link to download the zip in the dropdown menu (or clone the repository if you are familiar with that). 

You may use the same virtual environment as for imageQCpy.

Change directory to the folder above the folder called src (in the imageQC_dash folder).
```bash
cd <to the folder above folder src>
pip install -e .
```

If imageQC_dash is to be run not locally on a computer where imageQCpy is run, you will need to locate the automation templates of imageQC with an .env file. Create an empty txt file called .env in the imageQC_dash folder containing the path to your config folder for imageQC where automation templates are saved:
```bash
IMAGEQC_CONFIG_FOLDER="...your config folder path..."
```