<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/iQCdash_icon128.png" />
Welcome to the imageQC_dash wiki! 

***

It is under construction....<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/warning.png" />

**imageQC_dash** is a Dash application, i.e. a web application with interactive data visualization. imageQC_dash can visualize results from constancy testing generated with automated analysis in imageQC. 

Previously (until imageQCpy v3.2) the dash part was integrated / included in imageQC. From v3.2 it was continued as a standalone application to facilitate running the application on a server independent on running the full imageQC with its graphical userinterface. The application can be run locally on one computer or on a server available to many users. 

Currently we also work on a solution to run the dash application on our intranet. For this we are planning to use the concept of MinIO Object Storage for the server to access configuration files and result files. To be continued...

The example webpage below shows how the example dataset from [tests/data](https://github.com/EllenWasbo/imageQC_dash/tree/main/tests/data) displays when running imageQC_dash. The tests/data folder contain a config folder for imageQC and a results folder. You may run this example by defining the tests/data/config as the config folder for imageQC_dash using .env file. Read about this in chapter Getting started.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/iQCdash_example.png" />
