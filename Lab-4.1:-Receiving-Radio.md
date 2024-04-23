# Introduction and Setup Instructions

In this lab we are going to configure the RTL-SDR to receive radio signals, and discover the different features of SDR# (SDRSharp).

Step 1: Configure the RTL-SDR drivers
* Follow the instructions provided from the official documentation of the RTL-SDR [linked here](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/). Navigate to the section titled “SDR# (SDRSharp) Set Up Guide” and follow the steps.
> ⚠️Be careful when you reach the step where you are using Zadig.exe as you could accidentally overwrite an important driver on your machine! ⚠️

Step 2: Configuring SDR#
* Now that the drivers are configured, we can begin exploring SDR#. There are many settings within SDR#, but we’re going to focus on a few to maximize the audio quality of the frequencies we’re receiving.
* Under the Radio tab, we have several options to choose from. The main ones we’ll focus on are WFM, NFM, and AM.

For the time being, select WFM (Wideband Frequency Modulation). Under the “Source: RTL-SDR USB” tab, check the ‘Tuner AGC’ box. Tuner AGC enables the RTL-SDR tuners Automatic Gain Control. The AGC's attempt to automatically optimize the signal-to-noise ratio of the signals.

***
Deliverable 1: Provide a screenshot of SDR# showing the RTL-SDR is recognized by the software. 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/adfda0e0-bc27-4be9-a670-5ad20f77ec88)

***

Deliverable 2: Provide a screenshot of SDR# showing you were successfully able to receive FM. 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/eb18aec4-372f-4404-9b57-3b07ed614805)

What’s the frequency? → 98.900 FM
What type of content is being broadcasted? → Music
Is there any Metadata? → Yes, told us the music name and station (Put You in a Song by Keith Urban on WOKO station)

***
Deliverable 3: Record a 10-30-second snippet of the frequency you found. Can you hear it clearly? Did you use any additional techniques to “clear up” the frequency?

https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/cdcfc60c-03cb-4061-bd63-c541effc2fb7

Recording from 105.1 FM – “Living on a Prayer” came through very clearly and we did not need to clear off the frequency. However, we could have brought the hardware outside so that the building walls did not interfere with the signals as much as they likely did.