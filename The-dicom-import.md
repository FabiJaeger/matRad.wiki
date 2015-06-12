The import of patient data in the DICOM format is currently under development. If you wish to test the beta release of the import GUI you can check out the matRad/dev-branch.

## Importing patient data

1. [Preparing the patient data for import](#step1)
2. [Starting the import GUI](#step2)
3. [Completing the import](#step3)


<a name="step1" /a>
## Preparing the patient data for import

As of now, all *.dcm files need to be located in the same folder (no subfolders) for the import to work. That means all ct-images and the structure file need to be contained in this folder. You can add more than one patient to this folder, as you are able to specify a patient , ct-series and structure set later during the import.

<a name="step2" /a>
## Starting the import GUI

To start the import you first need to add the folder _dicomImport_ to your path. You can do so by: _right-click_ &#8594; _Add to Path_ (Make sure you are on the _dev_ branch, as the folder _dicomImport_ is not part of the _master_-branch).  
Now you have access to the matRad-functions designated for the dicom import. To start the GUI you can simply type _matRad_importDicomGUI_ in your Command Window.