# How To Use Hindsight Software
## Software: Hindsight Image Analyzer How-To-Use

## Objective:
This software was developed with the intention to analyze images of holes drilled by a rover
that uses a dust removal tool inside an abrasion. The software utilizes image sets generated inside
an atmospheric chamber that represents the Mars atmosphere. This software allows for the continuous
testing and calibration of dust removal tools while remaining in the desired atmospheric pressure. 

## Tools:
The Hindsight software is developed in python using various libraries including Open CV, 
Tkinter, Pandas, Numpy, and Matplotlib. These tools are used to assist in image processing, data
storage, and graphical user interface(GUI) display. The software also integrates MatLab librarys
to carry out tasks such as image color segmentation for dust detecion in Rock - E and a few other
rock types.

## How-To-Use:
The Hindsight Image Analyzer software is developed to be fast and easy to understand and is 
broken up into windows for the graphical user interface(GUI). This comunicates with the pandas
dataframe that houses the image data necessary to carry out image maniputlations to detect dust in the image.
To start we will go over the front end of the software which was devloped using tkinter.

### Browse Window:
The browse window is the initial window that the user will see upon starting the program. This 
window has two buttons on it and an entry bar. The "Browse..." button will open up a directy browser for
the user to select a single image set or any number of image sets (we recomend for fastest results to run
a range of 1 to 5 sets a time). Once the user has highlighted their desired image sets and selected "open"
in the directory the user will be returned to the browse window and will need to press the "Select" button
to move on to the Analyzer window and send the file path data to the next section of code. The entry box
can also be used to manually enter in file paths but after the desired path is enterd the user will still
need to press "Select" to move forward. Next is the Analyze window

### Analyze Window:
Once the user has selected a number of image sets and pressed "Select" in the Browse window they
are directed to the Analyze window. This window is the main section of the software that will be 
interacted with the most during processing the image sets. On this window the user will see at the top of 
the frame the file base path which houses the information for which file the images are in and then below 
that are the file paths for the individual images. Next to the base path is a "Change File" button that 
allows the user to select different images for a new run. In the right of the frame the user is given a 
drop down menu that allows them to select the rock type that will be tested. On the left of the frame 
towards the bottom there are check boxes that permit the user to select what type of image analysis they 
would like to run.Below the "Change File" button there is a "Send Configuration" that is used once all 
desired check boxes and image sets have been selected. Once the "Send Configuration" button is selected 
the GUI will create a config class object that allows the Pandas data frame to access the data needed to 
analyze the images. This data contains the rock type, run type, base path, and file names. With using the 
base path and file names
the Pandas dataframe will place the image sets into groups. If an image set has more than one "after"
image, and image set will be created for each after image. 

	For example, and image set that has two "after" images:
	(abrasion020_abraded.jpg, abrasion020_after1.jpg)
	(abrasion020_abraded.jpg, abrasion020_after2.jpg)
			
After the image pairs have been generated in the Pandas dataframe and the configuration has been 
sent to the backend, the user will be able to press the "Run" button. Once this button is pressed the 
backend will read from the configuration data what type of rock type is being run and what image analysis 
type is being run. The Pandas dataframe will then apply the necessary functions to the image pairs and 
then place the result in the set of images.
			
	For example:
	(abrasion020_abraded.jpg, abrasion020_after1.jpg, analyzed_image_data.jpg)
	
Once the data frame has completed analyzing, the image sets will be displayed with the "after" 
image and the "analyzed image data" next to each other for each image pair that was run using Matplotlib. 
This is done to aid in readability and understanding of program output. If the user is satisfied with the 
outcome of the test the user can select the "Save" button to save all the "analyzed image data" that was 
created during the most recent run. This saves the "analyzed image data" to the file where the image sets 
where selected from.
						

