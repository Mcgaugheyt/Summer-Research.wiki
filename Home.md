***Purpose***

The purpose of this project is to turn a functioning antiquated instrument into a user friendly, modern instrument. Most high schools and colleges have at least one of these still sitting in a back corner of a storage room somewhere. They used to be extremely useful instruments but as technologies rapidly advanced they fell by the wayside. These instruments can be easily and inexpensively renovated. For example, Amend, Morgan and Whitla showed a way to modernize the Spectronic-20 in their research for around $10.(2) They attempted to eliminate a vacuum tube from the instrument by replacing it with a modern circuitry. The vacuum tubes can take up to half an hour to warm up so they wanted to make the instrument more efficient. I want to go several steps further and completely modernize the entire instrument. This would allow them to be brought back into labs as a valuable instrument and classroom a teaching mechanism. This project can be broken down into three main goals. The first goal is to remove the current inner workings of the Spectronic-20 and replace them with the Raspberry Pi sensing and computing system. The second goal is to develop the software to interpret the data and run the new touchscreen interface. The third goal is to create standard solutions to calibrate the renovated instrument with. 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/B%26L_Spectronic_20_Colorimeter_Cat_no33-29-40_tp_verso.tif/lossy-page1-1280px-B%26L_Spectronic_20_Colorimeter_Cat_no33-29-40_tp_verso.tif.jpg)

***Goal 1:Renovation***

The instrument works by sending light from a source through several lenses into a sample. The sample then allows certain wavelengths to pass through while dispersing others. The output is collected and analyzed then displayed on the needle dial based on the amount absorbed. The current internal workings operate according to figure 1. 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/28/Figure_1_Colorimeter_Cat_no33-29-40_p3.tif/lossy-page1-1485px-Figure_1_Colorimeter_Cat_no33-29-40_p3.tif.jpg)
Figure 1-Optical Diagram3
 
I propose to replace the photodetector with a TSL2591 photodetector module that is compatible with the Raspberry Pi.(4) Figure 2 provides a detailed diagram of the TSL2591 sensor.This module will plug straight into the Raspberry Pi alllowing for easy incoperation and is compatible with the Raspberry Pi computing system.

![](https://cdn-shop.adafruit.com/1200x900/1980-01.jpg)
Figure 2- TSL25914 

The current electrical system will be replaced by a Raspberry Pi model 3 B. The 3B has a 1.2GHz 64-bit quad-core ARMv8 CPU, which is substantial computing power for this application.4 This system will collect the data from the compatible new photodetector model. Then it will run it through a software program also developed in this project. Then display it on the new touch screen display. Figure 2 shows the current exterior of the Spectronic-20. The major change to the exterior will be the replacement of the needle dial with a touch screen display. 

***Goal 2:Software***

The Raspberry Pi is a perfect platform for this application. All Raspberry Pis come from the manufacturer un-programed by design. This allows them to be used for a vast number of applications. This would allow me to easily develop and input the software onto the Raspberry Pi to run the Spectronic-20. I plan to develop software to take the values from the new photodetector and turn them into usable data. I also plan to produce step-by-step instructional videos on how to operate the instrument as well how it analyses a sample. These how to videos would be available on the help menu of the software. 
	The Raspberry Pi also has a number of different input locations. For instance, there is a site dedicated to the new photodetector interface. There is also a built in wireless capability that would allow a technician using the instrument to wirelessly email or print his/her data. In addition there is an on board HDMI port to allow for the incorporation of a touch screen. If someone did not want to use the touch screen they could easily attach a monitor through HDMI or USB along with a Bluetooth keyboard and mouse.(5)
	The Raspberry Pi will not only allow for more rapid interpretation of data but more precision in interpretation. The current instrument requires the operator to interpret the value based on the needle display. The Raspberry Pi would take out the human error and increase the precision. A human may read slightly over or under. Also a human cannot differentiate in the spaced between tic mark while a computer can produce an exact value. 
      
  __This repository contain the software developed/utilized by this project.__


***Goal 3:Calibration*** 

Since the insides of the instrument will be totally replaced it will require a great deal of calibration. In order to calibrate the instrument numerous standards must be made. After these standards are made they will be run through other instruments in lab to learn more about them. The standardized solutions then have to be placed in the Spectronic-20. The Spectronic-20 then outputs data. That data has to be analyzed and the software has to be adjusted to fit the know values from other tests. The operator’s manual outlines calibration with several different solutions. The primary solutions recommended for calibration are cobalt solutions or potassium dichromate solutions .(3) 

The calibration process is almost like teaching the instrument. For example, you have a sample that you know lets five percent of a certain wavelength through. That percentage is found from other test you have preformed on the sample. You then put the sample into the instrument. It read the sample and you tell it is a five percent. Then you repeat the process with other known values like ten percent or fifteen percent or twenty-two percent. That way when you put in an unknown, the instrument has a background to judge it on. 

 
***Biblography:***

1) Skoog, D. A. & West, D.M. & Holler, J. F. & Crouch, S. R. (2013). Fundamentals of Analytical Chemistry. MA: Cengage Learning.

2) Amed, J.R. & Morgan, M.E. & Whitla, A. (2000). Inexpensive Digital Monitoring of Signals from a Spectronic-20 Spectrophotometer . Journal of Chemical Education,77(2), 252-253.

3) Thermo Spectronic. (2001). Operators manual for Spectronic 20 Series Spectrophotometers, NY: Thermo Electronic. 	http://www.cienytec.com/PDFS/Espec_SPEC20_OpMan_ing.pdf

4) AMS AG. (2013). TSL2591 Datasheet, Austria. https://www.adafruit.com/datasheets/TSL25911_Datasheet_EN_v1.pdf

5) https://www.raspberrypi.org/products/raspberry-pi-3-model-b/
 