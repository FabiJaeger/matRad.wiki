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

You should see something like this:  
[[/images/dicomImport/dicomImportGUI_empty.png]]

<a name="step3" /a>
## Completing the import

Now you can choose your patient directory. Simply click the _Browse_ button and you can navigate to the desired directory. After choosing a folder, it will directly be analyzed for different patients, image series and structure sets.
The Result will look something like this:  
[[/images/dicomImport/dicomImportGUI_withPatients.png]]

Now you can choose your patient, image series and structure set. On the right hand side you can see the resolution of the chosen image series. You can adjust these values to interpolate a cube with a new resolution (if your image series contains non-equally spaced slices you have to specify a resolution). Now you can click on _import_ to start the import.  
You will see a waitbar pop-up:  
[[/images/dicomImport/dicomImportGUI_waitbar.png]]

Your command window will show you the following output:  
[[/images/dicomImport/dicomImportGUI_Output1.png]]  
[[/images/dicomImport/dicomImportGUI_Output2.png]]

After the import has finished, a 'Save as'-dialogue will open to save the imported data in a *.mat file.  
[[/images/dicomImport/dicomImportGUI_savePatient.png]]

Now you can use this patient data set just like the ones provided with matRad.