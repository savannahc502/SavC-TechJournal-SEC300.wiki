# Pre-Lab Lecture Notes 

Important Definitions: 
* _Radio Frequency (RF)_ is a form of non-ionizing radiation and falls on the lowest end of the electromagnetic spectrum. RF technology enables _wireless communication_. 
* _Oscillation_: the completion of a full cycle, where the wave travels from its highest point (peak) to its lowest point (trough) and back to the peak again.
* _Frequency_: the number of oscillations or cycles a radio wave completes in one second, measured in hertz (Hz).
* _Amplitude_: the measure of the height or strength of the wave, representing the distance from the baseline (zero point) to the peak of the wave.

<p align="center">
  <img src="https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/f2c12247-c330-4b5b-b4b8-e615c61d7935"
</p>

Many household and everyday items use Radio Frequency. Some of the most common ones are: Phones & WiFi, Microwaves, TV’s & Remote Controls, Bluetooth Appliances, Digital Thermometers, Heart Monitors, AM/FM Radio
* There are delegated radio frequencies for emergency purposes.

***
Transmission of Radio Frequencies: 
* RF waves are generated using electronic devices called transmitters.
* Transmitters contain oscillating circuits that produce RF signals when supplied with electrical power.
* These signals are then radiated into the surrounding space as electromagnetic waves.
  - 1 Oscillation = 1 Hz.
  - 1MHz = 1,000,000 Hz / 1 Million Oscillations per second
  - 1GHz = 1,000,000,000 Hz / 1 Billion Oscillations per second

Receiving Radio Frequencies: 
* RF waves are received and detected by devices equipped with antennas and receivers.
* Once the antenna captures the electromagnetic waves, it induces an alternating current (AC) in the antenna's conductive elements, corresponding to the frequency of the received signal.
* The receiver processes these electrical signals with a tuner, extracting the transmitted information for various applications. 

***
# Lab: Heat Mapping Site Survey
Heat Mapping: visualizing and analyzing the distribution and strength of Radio Frequency signals within a given area.
* Mobility Engineers will often create a “HeatMap” that visually represents the signal strength and coverage boundaries of a given area.

Lab Goal: Build a floor plan, import it into the app [NetSpot](https://www.netspotapp.com/wifi-analyzer/), and scan the Radio Frequencies in the app > This product is actually no longer free, so we now are trying Ekahau Heat Map

Lab Procedure: 
* Use [Draw.IO](http://draw.io/) or a similar tool to build a floorplan of the floor that you will survey. You can also import a floor plan. 
* Open [Ekahua heat map](https://www.ekahau.com/solutions/wi-fi-heatmaps/) and create the map using the instructions provided in the application 
  - In our case we uploaded an image from Google Maps and created the heat map from there. 

![idxmap](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/b3d18a4c-3bb6-4cf7-a68a-f38e38e2d506)

![completedheatmap](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/0a4ab795-177e-4964-bf33-2a5536a5ca15)


***
# Post Lab Questions to Think About: 
* What do you notice about the heatmap?
* Are the results surprising at all?
* If you were to take another heatmap survey what would you do differently?
* Do you notice any areas of weak signal?
* If you were the network administrator for this network, what changes would you make to ensure all users have a good signal from any location in your map?

***
# Further Readings
* [SolarWinds: What is a Wi-Fi Heat Map?](https://www.solarwinds.com/resources/it-glossary/wi-fi-heat-map)
* [SecureEdge: WiFi Heat Map: A Complete Guide for Better Coverage](https://techgrid.com/blog/wifi-heatmaps-guide)
* [NetSpot: Use WiFi Heatmap for network improvements](https://www.netspotapp.com/wifi-heat-map/wifi-heatmapper.html)
