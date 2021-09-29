### See the screencast of the interactice CSMM tool usage here:
<div align="center">
  <a href="https://www.youtube.com/watch?v=ZyYX9_i0z_k"><img src="https://img.youtube.com/vi/ZyYX9_i0z_k/0.jpg" alt="Interactive_CSMM screencast"></a>
</div>

	
# 1.	
Download all files from https://github.com/EvgenyZhvansky/Interactive_CSMM in any directory 
Choose the directory as a working directory in MATLAB (R2019b tested).


# 2.	
Run a script using the "CSMM" command in the MATLAB console.


# 3.	
Load .mat file data examples (https://disk.yandex.ru/d/YM13vh6ehGvcFQ).
You could prepare your own .mat file from the .imzML file as described in the [16](https://github.com/EvgenyZhvansky/Interactive_CSMM/wiki/Manual#16) section of this manual. 

![](https://user-images.githubusercontent.com/3882993/131262310-70c7276a-3388-48ac-a5f3-7a178f99c33e.png)
 

# 4.	
You will see a black CSMM region and empty figures. To build CSMM you should set the first reference pixel by crosshair cursor (click any pixel from the black region). 

![](https://user-images.githubusercontent.com/3882993/131262347-ad3b80c3-8f1e-47c5-a4e4-c400ffbd8c5b.png)
 
# 5.	
You can see CSMM on the right panel on the top left figure; CSMM median smoothing on the top right figure. Map of the boundaries of homogeneous regions is on the bottom left figure, and the mass spectrum of the reference pixel is shown on the bottom right (displayed with chosen m/z binning) figure.

![](https://user-images.githubusercontent.com/3882993/131262373-ede42c8c-1959-45d9-b87e-f37e30e09867.png)

# 6.	
You can change the mass range by putting appropriate values in the “high m/z” and the “low m/z” fields. And choose the “m/z binning” step for your data. Note that the binning step should be smaller than the m/z range value and the min m/z should be smaller than the high m/z. Otherwise, the program corrects input values.
![](https://user-images.githubusercontent.com/3882993/131262393-f5f17f42-a7fa-421f-9637-b01261a4775c.png) 
If you put a value for “high m/z” which is lower than the “low m/z” value, the “high m/z” value will turn to “low m/z” + “m/z binning” +1 after the next click.

![](https://user-images.githubusercontent.com/3882993/131262427-94a770c8-23be-4b45-89e1-e1e17e5fe29e.png)

![](https://user-images.githubusercontent.com/3882993/131262442-40ca9909-95be-4241-9efb-7c7ac794026f.png)
  
All values can be decimals with a dot as a delimiter.


# 7.	
If you press the Esc button, the previously downloaded .mat file will be loaded again and you will start by choosing the first reference pixel as in step [4](https://github.com/EvgenyZhvansky/Interactive_CSMM/wiki/Manual#4).

# 8.	
Annotation. 
You can match the region and the number, firstly enable saving mode. For this purpose check the box “Save”.
 
![](https://user-images.githubusercontent.com/3882993/131262475-1eadbeee-c974-4b23-b436-df699ab2fa58.png)

# 9.	
Saving properties
Before saving you can choose the quality of an image: 300 or 600 dpi. 

![](https://user-images.githubusercontent.com/3882993/131262511-3b68b0f0-ab3e-44be-b8a9-d96805342d06.png)

# 10.	
In the “Save” mode after any click at CSMM (choosing a new reference pixel) the screenshot file is saved in the png_maps folder. And the next information adds into the zones_and_filenames.txt file:
	 —  assigned zone number
	 —  X coordinate
	 —  Y coordinate
	 —  Screenshot image name (format: number of the click in the current session, X,Y, .mat filename, saving data and time)

![](https://user-images.githubusercontent.com/3882993/131262545-ff834c38-7211-4e46-aee2-071778a19a1f.png) 

# 11.	
For correct annotation firstly set the zone number,
![](https://user-images.githubusercontent.com/3882993/131262576-e12344b7-4a54-45ee-bd4a-ef4821c1a8a5.png) 
then click the reference pixel. 
![](https://user-images.githubusercontent.com/3882993/131262595-d3099fa9-f3d7-423d-abea-5ce1eb65474b.png)

# 12.	
The folder containing all the data has the name of the loaded .mat file. This folder is created if it does not exist at first reference pixel choosing, otherwise, the data will be added (appended) to the existing ones. File zones_and_filenames.txt also is appended with new lines if it exists or is created otherwise. 
If you need to fill the file/files from blank, delete zones_and_filenames.txt or the whole folder.


# 13.	
Also in the “Save” mode after any click at CSMM (choosing a new reference pixel), the  .mat file is saved in the mat_files folder. The file names are the same as png files have (see section 9). In these structures in the dot variable X, Y of the reference pixel, assigned zone number, spectrum in the m/z versus intensity format, and CSMM data are saved. You can plot CSMM from the Matlab console, for example, using the “figure, imshow(dot.cosine_map)” command.


# 14.	
In the figure_maps folder, the corresponding .fig  files are saved. You can open them by using the built-in Matlab GUI.


# 15.	
You can quit the program using the “Exit” button. You may need to click anywhere inside the window after clicking “Exit” to finish the process.


# 16.	
Create .mat file
File imzml2mat.py must be in the containing an imzML file folder. The directory and its subdirectories should not contain any other imzML file.
You could load imzML data from an open repository, e.g. [here](https://www.ebi.ac.uk/metabolights/MTBLS176/descriptors).
See the screencast of the creating .mat file here:
<div align="center">
  <a href="https://www.youtube.com/watch?v=MVzY6GZDLbk"><img src="https://img.youtube.com/vi/MVzY6GZDLbk/0.jpg" alt="File preparation screencast"></a>
</div>


# 17.	
Open imzml2mat.py. The program asks to input a Z-coordinate. If you are going to process 3D imaging data, input the corresponding coordinate. If you have 2D data, input any, e.g. «1» or «0». 
If you have input the wrong Z-coordinate, the program offers you a list of possible values. After correct input and proper calculations, the program outputs the full name of the created .mat file.


# 18.	
If you have more data points than your operative memory can hold (e.g. you have too large peak-lists in spectra), the program will raise a corresponding error. In this case, you should change your imzML file to have less data, when your mass spectrometer’s proprietary software creates an imzML file. The first option is to set the SNR threshold, the second  — use centroids spectrum with an appropriate binning, or the third possibility is to reduce the m/z range.