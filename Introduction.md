# Hindsight: Image Analyzer For Dust In Rover Drilled Abrasions

##  Northern Arizona University: SICCS 
##   - In collaboration with - 
##  Jet Propulsion Labratory: Caltech

## Date: April 2018

## Client: 
### Iona Brockie - Mechatronics Engineer with JPL

## Team Hindsight:
###    Members:
### 	Charles Beck
### 	Alexanderia Nelson
### 	Adam Pacquett
### 	Hunter Rainen

### Overview
        We are Team Hindsight, and we are working on the project ‘Image Analysis of Abraded Rocks to Determine Dust-Free Area’. Our project sponsor is the Jet Propulsion Laboratory (JPL) at the California Institute of Technology with our main point of contact/client Iona Brockie, a Mechatronics Engineer at JPL.
JPL is a federally funded NASA research and development center whose primary role is to construct and operate planetary robotic spacecraft. Mars is one planetary body that JPL has been actively carrying out scientific missions on over that last few decades. JPL’s newest rover, Mars 2020 (M2020) will aim to further deepen our understanding of whether or not the red planet was once habitable. Specifically, the primary goal of M2020 will be to look for evidence of past life on Mars by analyzing and collecting samples of the Martian surface by drilling into rocks, which will then be picked up by a future mission.
        
        In its quest to find evidence of past life, the M2020 rover will use a suite of tools including an onboard drill with a set of drill bits to take measurements of the soil/rock and potentially collect samples from the Martian surface to return to Earth later. To identify what samples to take, the rover is equipped with a Planetary Instrument for X-ray Lithochemistry (PIXL) camera. The PIXL camera looks at a particular region and analyzes it for chemical compounds and elemental makeup. However, before instruments like PIXL can analyze samples, the rover needs to overcome a problem inherent to drilling. When the rover drills into a rock, it creates a lot of dust, obscuring the hole. JPL then blows dust out of the hole using compressed gas.

	Team hindsight’s goal is to create reliable software to automatically analyze the effectiveness of this gas Dust Removal Tool (gDRT). Our tool will look at before and after images of dust being blown out of the hole and return the area covered in dust after using the gDRT. 
The solution we envision will have a graphical user interface (GUI) that will let users select which rock type to analyze and how to analyze it. Then, the GUI will send the information selected by the user to another program that will handle the image processing using industry standard computer vision algorithms. By automatically analyzing these images with a program, our team will save JPL many weeks of testing and improve the accuracy and consistency of their results.
