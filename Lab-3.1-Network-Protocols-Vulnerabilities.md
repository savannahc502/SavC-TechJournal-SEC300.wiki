# Pre-Lab Lecture Notes
## Wireless Communication Technology Generations
Our Wireless Communication Technology is categorized by generations. Each generation implements various major technological advancements. 
* 1G: Released in the 1980’s. These analog networks enabled basic voice calls but had limited capacity and security.
* 2G: Released in the 1990’s. 1G analog was phased out and replaced with digital networks. Introduced SMS.
* 3G: Released in the early 2000’s. Added video calling and mobile internet access. 
* 4G: Released around 2010. Significantly increased the speeds of 3G, and supported new technologies like LTE, and VoLTE (Voice over LTE).  
* 5G: Current. Significantly faster than 4G LTE, and can handle 100x more in traffic capacity than LTE.

## Common Network Protocols (2G & 3G)
* Code-Division Multiple Access (CDMA, or CDMAone) was used in 2G cellular networks across the United States. It then evolved into CDMA2000, which was released as a backwards compatible 3G replacement to CDMAone. 
  - CDMA allows numerous signals to occupy a single transmission channel, optimizing the use of available bandwidth. The technology is used in the 800 MHz and 1.9 GHz bands.
* Global System for Mobile communication (GSM) was a Time-Division Multiple Access (TDMA) based protocol. It was the most common 2G technology and was used globally. The 3G replacement for GSM was the Universal Mobile Telecommunications System (UMTS).
  - GSM digitizes and compresses data, then sends it down a channel with two other streams of user data, each in its own time slot. It operates at either the 900 MHz or 1,800 MHz frequency band.

## Common Network Protocols (4G & 5G)
* Long Term Evolution (LTE) is based off the GSM and UMTS standards. LTE is a 4th Generation (4G) standard, and is significantly faster than its 3G counterparts. Verizon and AT&T pushed LTE, while Sprint was pushing for WiMAX.
* Worldwide Interoperability for Microwave Access (WiMAX) was another 4G competitor. However, WiMAX didn’t use a technique to encode digital data on multiple carrier frequencies, but LTE did. As a result, Sprint changed course and began to support LTE across its network, and WiMAX began to disappear.
* 5G New Radio (5G NR, or just 5G) is the latest technology that is a part of the 5th generation network. It was designed to be the global standard for the air interface of 5G networks. It is considered the successor of LTE.

## SMS Phishing 
SMS Phishing (Smishing) is a social engineering attack that involves sending malicious text messages with the goal of tricking people to download malware or reveal sensitive information. 

## SS7 (Signaling System 7)
* Set of telecommunications protocols used for setting up and managing phone calls
* Developed in the 1970’s, still used today
* Leading protocol for connecting network communications worldwide
* Provides call routing and translation, used for determining the best path for a call to reach its destination
* SMS (short message service) relies on SS7 for message delivery
* Provides surveillance capabilities for law enforcement and intelligence agencies
* Unfortunately, highly vulnerable to MiTM type attacks…
* Very simple exploits allow attackers to gain access to cell phone locations, eavesdropping on messages and calls
* Attacks can easily reset account passwords using intercepted SMS based 2FA

## SIM Swapping
* Social engineering attack against cell phone carrier
* Attacker convinces carrier into switching the victims number to a different device
* Attack has control over the device that the victim’s number is now paired with
* Used as one step in a larger attack to gain access to social media or bank accounts
* Attackers can now reset account passwords via SMS without knowing original passwords

## Network/Signal Jamming
* Form of DoS attack intended to disrupt a wireless connection
* The act of sending “noise” that will target a frequency band to disrupt genuine communications operating on that frequency
* Signal jamming devices are relatively easy to access
* Highly illegal

***
# Lab 3: Network Protocols Vulnerabilities 

PLMN: PLMN means Public Land Mobile Network and is the mobile operator cellular network. Each PLMN has a unique code that combines with the MMC, or Mobile Country Code, and the MNC, Mobile Network Code. 

PCI: PCI stands for the Physical Cell ID and is the identifier of a network cell in the physical layer. It is an important parameter used in both LTE, Long-Term Evolution, and 5G cellular networks. It is assigned to each cell within a network to tell the difference between neighboring ones. 

TAC: TAC or Type Allocation Code is the first eight-digit portion of the 15-digit IMEI or 16-digit IMESV. Tac is used to identify a cellular device’s manufacturer and model number, along with what it approved. It was formerly known as the Type Approval Code. 
	
LTE: LTE stands for Long Term Evolution, or known as 4G LTE. It’s standard for wireless data transmission for tasks such as downloading websites, music, and videos. 

SIM: SIM stands for Subscriber Identity Module. A SIM card is given to you by your provider when you purchase a cellular phone and want to connect it to cell towers in order to have access to data. The SIM card is used to authenticate the user and ensure that they are accurately billed for used airtime. The SIM card also stores phone messages, directories, information on roaming, and voice and data services. 

EARFCN DL: This stands for E-UTRA Absolute Radio Frequency Radio Number. It is used as a unique identifier for radio frequency channels in LTE, or Long Term Evolution, cellular networks. It is associated with identifying the carrier frequency, bandwidth, and duplex mode of the channel. EARFCN DL is a ten-bit number that can range from 0 to 65535. 


***

Finding 1: You cannot rely on the PCI number to determine which Cell Tower is your own. PCI numbers are assigned to a group of cell towers on a similar network (it gets more specific than that but the important concept is that multiple cell towers can have the same PCI). However, each tower will have its own EARFCN DL to specify the exact radio frequency channel that the tower uses for downlink communication, which can help identify a unique tower. This was a lesson Savannah learned while trying to find her cell tower and initially mistaking one in Colchester as hers, when the actual tower is closer to UVM’s University Heights. 

Finding 2: A good download speed is at least 100Mbps (Milibites per second) and a good upload speed is at least 10Mbps. Luckily phones will have 10 MHz (Megahertz) depending on the provider and how far away the tower is.  

Finding 3: Uplink and downlink frequencies are related but different. The downlink frequency is what the cell tower uses to transmit data to the mobile phones it is serving, which is why it is unique and is used as a part of the EARFCN DL identification scheme. Uplink frequency is what the phones use to transmit data back to the specific cell tower, which is why the frequencies for each tower tend to be close to one another. For example, Savannah’s cell tower frequencies: 


***
# Further Readings
* [Tech Target: SS7 Attacks](https://www.techtarget.com/whatis/definition/SS7-attack)
* [TechTarget: Sim Swap Attacks](https://www.techtarget.com/whatis/definition/SIM-swap-attack-SIM-intercept-attack)
* [IBM: What is Smishing?](https://www.ibm.com/topics/smishing#:~:text=Smishing%20is%20a%20social%20engineering,messages%E2%80%94and%20%E2%80%9Cphishing.%E2%80%9D)
* [Alcatel-Lucent: Top Threats to Mobile Networks and What to Do About Them](https://www.webtorials.com/main/resource/papers/lucent/paper94/MobileNetworkThreats.pdf)
* [Twilio: How to Determine Good Cellular Signal Strength](https://www.twilio.com/docs/iot/supersim/how-determine-good-cellular-signal-strength)
* [Waveform: How to Create a Cell Tower Map by Wardriving](https://www.waveform.com/a/b/guides/find-cell-towers-wardriving)
* [Waveform: 5 Best Ways to Locate & Map 4G & 5G Cell Towers Near You](https://www.waveform.com/a/b/guides/cell-tower-mapping)