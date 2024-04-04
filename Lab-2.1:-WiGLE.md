# Pre-Lab Lecture Notes

Some material may be copied from my notes, textbooks, online sources, and Champlain College's materials. **Copying from this or any of my wikis is discouraged due to your risk of committing plagiarism and copyright issues.** 

***
## RF Regulators
Several government agencies and professional organizations that govern RF: 
* The Federal Communications Commission (FCC)
  - Primary government organization responsible for defining what radio frequencies are used by what in the United States.
  - Power to set rates and fees, assign specific radio frequencies, enforce competition, commercials, and more.
* The National Telecommunications and Information Administration (NTIA)
  - An agency of the US Department of Commerce
  - Advising about policies   
  - Promotes deployment and adoption of broadband internet
* The Institute of Electrical and Electronics Engineers (IEEE)
  - World’s largest technical professional organization dedicated to advancing technology for the benefit of humanity. 
  - They have developed several wireless standards such as:
    - 802.11g (Wi-Fi 3, 2.4GHz, 54Mbps Top Speed)
    - 802.11n (Wi-Fi 4, 2.4GHz & 5GHz, 288-600Mbps Top Speed)
    - 802.11ac (Wi-Fi 5, 5GHz, 3.5 Gbps Top Speed)
    - 802.11ax (Wi-Fi 6, 2.4GHz & 5GHz, 9.6Gbps Top Speed)
    - The Wired Equivalent Privacy (WEP) Protocol
* The Wi-Fi Alliance (owners of the Wi-Fi trademark)
   - Pushes for global Wi-Fi adoption. 
   - Creators of several encrypted security protocols, such as: WPA-Personal, WPA-Enterprise, WPA2-Personal, WPA2-Enterprise, WPA3-Personal, WPA3-Enterprise
   - Utilized by Wi-Fi Routers, and any modern cellular or personal device.

***
## Frequencies Allowed
Permitted to Use Without FCC License: 
* Citizens Band Radio Service (CBRS): Used for short-distance communication. Citizens Band operates on 26.965 MHz and 27.405 MHz. The most common usage of these frequencies are from Truckers. 
* Family Radio Service (FRS): This is most commonly known for being used in Walkie Talkies. FRS two-way radios have 22 channels that operate on the 462-467 MHz range. FRS works better in urban applications.
* Multi-Use Radio Service (MURS): Similar to FRS, this radio is also used for walkie talkies. It operates on channels in 151-154 MHz frequency range. MURS works better in rural applications.

***
## Frequency Laws
If a Federal court finds that a Personal Radio Service (E.g. walkie talkie) station operator has willfully and knowingly violated any provision of the Communications Act or any FCC rule, violations, fines, and imprisonment may be inflicted

The term “pirate radio broadcasting” means the transmission of communications on spectrum frequencies between 535 and 1705 kilohertz, or 87.7 and 108 megahertz, without a license issued by the FCC.

***
## Radio, Cell, and GPS Jamming
Signal Jamming is a pretty severe crime as these devices can interfere with communications networks utilized by police, fire, and emergency medical services, to the detriment of the public safety.
* 47 U.S. Code § 333 states that “No person shall willfully or maliciously interfere with or cause interference to any radio communications of any station licensed or authorized by or under this chapter or operated by the United States Government.”
* Violations are punishable by fines of up to $112,500 per violation, and could lead to criminal prosecution (including imprisonment) or seizure of the illegal device.

***
# Lab 2: WiGLE Ethics
This lab will use [wigle.net](https://www.wigle.net/) to explore Wi-Fi mapping and the ethics of wardriving. 

***
Before creating an account, here is a map of some of the data available on the heatmap: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/f0515ded-fc00-48b9-8e98-b25a4d4b4d2a)
* Purple is on the high end of network density, and there are a LOT of dots. This is not surprising given the population of Burlington and the fact that Champlain College is on S. Willard street. 

***
Now, I've created an account and have zoomed back in on that original image/area to see if any new information is available: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/62a06a98-1e6a-476e-8a0e-2c97a6120682)
* A lot more information is available, like the specific wifi network names, whether or not the wifi has encryptions, signal strength, first and last time network has used, etc. 

***
What is Wardriving and its purpose: 
* Wardriving is when one searches through Wi-Fi networks to find unsecured ones, and then possibly gain access to those networks. People may want to gain access to networks they are not authorized to be on to get free WiFi, steal user data, or commit illegal crimes. 

What is the legality of wardriving: 
* There is no specific law that prohibits one from accessing or collecting data from wireless networks (like WiFi) without authorization. However, it does become illegal when one accesses a wireless network without authorization (usually one that is unsecure/not encrypted) and gathers private information. Additionally, committing crimes via someone else's network is also still illegal. 

Personal opinion on this information being public (ethical or not): 
* I think that it is not inherently unethical to access an unsecured wireless network. Obviously, if you are committing illegal acts or stealing data for malicious purposes, I believe that is unethical. However, I do think it is unethical that WiFi and network providers don't do more to protect client data and educate them about network safety. I think the onus is on the provider to supply encrypted and secured wireless products to their consumers rather than it be on the individual consumer. 


Resources: 
* https://www.fortinet.com/resources/cyberglossary/wardriving
* https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://usa.kaspersky.com/resource-center/definitions/what-is-wardriving&ved=2ahUKEwj17cuj7aiFAxXCEmIAHSsiDzQQFnoECB8QAw&usg=AOvVaw1VeXnEuj8jRh18VdXvkLqq 

***
# Further Readigns

Context for Week 2: 
* [FCC - Jammer Enforcement](https://www.fcc.gov/general/jammer-enforcement)
* [Tripwire - What is RFID Skimming?](https://www.tripwire.com/state-of-security/what-rfid-skimming)
* [MITRE - CAPEC 609: Cellular Traffic Intercept](https://capec.mitre.org/data/definitions/609.html)
* [Comparitech - What is a relay attack?](https://www.comparitech.com/blog/information-security/what-is-relay-attack/)

Resources for WiFi standards:
* [ISEE Evolution of WiFi Standards](https://standards.ieee.org/beyond-standards/the-evolution-of-wi-fi-technology-and-standards/)
* [CBTnuggets - When to Use 802.11 a, b, g, b, nc: WiFi Standards](https://standards.ieee.org/beyond-standards/the-evolution-of-wi-fi-technology-and-standards/)

Resources for WiFi security:
* [Kaspersky - WEP, WPA, WPA2 and WPA3: Differences and explanation](https://usa.kaspersky.com/resource-center/definitions/wep-vs-wpa)
* [Avast - Wi-Fi Security: WEP vs WPA or WPA2](https://www.avast.com/c-wep-vs-wpa-or-wpa2)

Resources for Wardriving:
* [Fortinet - What is Wardriving](https://www.fortinet.com/resources/cyberglossary/wardriving)
