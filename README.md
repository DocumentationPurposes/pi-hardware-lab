# pi-hardware-lab
Research and development of a Raspberry Pi-based embedded system focusing on hardware-software integration!
Project Lead: Peng Zhou
Track: Electrical Engineering & Computer Vision
Timeline: May 12, 2026 to 
Project Overview: My goal with this project is to research and develop a handheld assistive device for the visually impaired. I will be utilizing a Raspberry Pi and Edge-AI to make a device that will identify common objects (such as the labels on grocery goods, be able to distinguish whether a cup is red or blue, etc) and provide auditory feedback to the user upon a physical button press.
Phase 1: Research and Foundational Studies
**1. Idea Conception and Problem Identification**
   I began this project by identifying a gap in current assistive technology. I first began by looking into problems that society and my family experience. I realized people -like my mother- who are visually impaired (whether they're colorblind, have astigmatism, are nearsighted, or face other issues) have technologies that are not truly adapted to their needs. While smartphones have apps such as Google Lens for object recognition, they present significant barriers:
   + **Complex UI** Navigation: Touchscreens are difficult for the visually impaired to navigate. Additionally, seniors often struggle with the lack of tactile feedback on modern devices. According to the Centers of Disease Control and Prevention (CDC), vision disability is one of the most common disability among adults in the US. As of 2012, around 4.2 million Americans aged 40 or older suffer from uncorrectable vision impairment; this number is expected to double by 2050 [1].
   + **Visual Strains**: Individuals with astigmatism or light sensitivity struggle to interface with bright smartphone screens.
   + **Lack of Tactility**: There are ciritical needs for buttons that provides eyes-free feedback.
My goal was to create a tactile device that, at the touch of a simple button, serves as the second eye and brain for the visually impaired individuals.
**2. Research and Component Selections**
     I conducted a hardware compatibility study for the Raspberry Pi 5 (8GB RAM) architecture. The selection process targeted tactile reliability and decreasing latency.
     **Core Processing & AL Inference**
     + Raspberry Pi 5 (8GB): I was gifted this by my cousin a year ago. It originally sat around collecting dust, but I realized the high performance ARM-based application made it ideal for an AI-driven device. The high clock speed is also vital for running the Edge AI locally so that the device can operate in real time.
     + Thermal Management: The CanaKit Raspberry Pi that I was gifted came with an active cooler. This will prevent thermal throttling admist the AI image processing.
     **Imaging & Connectivity**
     + Raspberry Pi Camera Module 3: The Raspberry Pi Camera Module 3 have Phase Detection Autofocus (PDAF) which is necessary for task like reading grocery labels or identifying small objects where fixed focus camera would lead to blurry results.
     + Mini-CSI Adapter Cable: I identified that the Raspberry Pi 5, unlike the older models, uses a 22-pin camera port taht is also smaller. Therefore, I had to source a Pi 5 Camera Adapter Cable to bridge this connection.
     **Input & Auditory Logic**
     + Tactile Feedback: I went with the 12mm Momentary Tactile buttons as it's cheap and provide a distinct feedback that is often absent in touchscreen applications.
     + USB-to-3.5mm DAC: The Raspberry Pi 5 do not have a 3.5mm audio jack, so I have resort to a USB Audio Adapter. This is essential as it allows device to output Text-toSpeech (TTS) narrations to standard headphones or a portable speaker.
       **Power & Portability**
       + 5v/5A Power Delivery: The USB-C PD Power Banks is capable of 15W+ output that is required for the high current power source to maintain peripheral stability in the Pi 5.

     
     
     

**References**
[1] Centers for Disease Control and Prevention. (2024, May 15). Vision Loss Facts. CDC Vision Health Initiative. https://www.cdc.gov/vision-health/data-research/vision-loss-facts/index.html
