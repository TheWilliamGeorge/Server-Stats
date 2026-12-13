# Server Stats Display

- BOM: [BOM.md](BOM.md) or [BOM.csv](BOM.csv)
- Journal: [JOURNAL.md](JOURNAL.md)
- 3D Model Files: See Enclosure.step/.stl/.x_t
- Full Assembly: [assembly](assembly)
- Code: [code](code)
- Enclosure Link: [Onshape](https://cad.onshape.com/documents/0e2e98401547229f6d8b7911/w/038e0544fdd15a68a593150d/e/4c07c3c454585c77361754f1?renderMode=0&uiState=6ae70b505a10138744b5f000)
- Full CAD Assembly Link: [Onshape](https://cad.onshape.com/documents/0e2e98401547229f6d8b7911/w/038e0544fdd15a68a593150d/e/f4c5db85a23541df97da49fe?renderMode=0&uiState=6b1e71b13043e81037e396b2)
- Schematic/wiring diagram files: [Schematic-Files](Schematic-Files)

*ONCE I'VE BUILT IT, AN IMAGE WILL GO HERE*

## What is this?
This is a small display unit that will show statistics about my Raspberry Pi and Oracle Cloud servers. It will run off USB Micro, and refresh about every 5 minutes or so, using WiFi to fetch data.

## How it works
The project will use a Raspberry Pi Pico running MicroPython code, connected to a ePaper display designed for a Raspberry Pi Pico. 
Three buttons will allow user input: one to force refresh the display, one to switch between the two different servers, and one to advance through the different pages for that server.
On the two servers that are providing statistics, a Python Flask server uses the psutil module to fetch information about the server. Since both these servers run Linux, psutil has maximum compatibility. This data is then formatted on the server and written to a JSON file. 
The client, which will be the MicroPython code running on the Pico, connects to this Flask server and requests access to the JSON file stored in the data folder on the server, which is the folder that is exposed via Flask. The data is then read pre-formatted from this JSON file by the PyPico and displayed.
Originally, the client code rendered a simulation of the ePaper screen in the terminal. However, I designed the code so that when I have the hardware, I can write a new class to display the information on the ePaper display, which would be interfaced with in a very similar way as the temporary simulation class. None of the rest of the client code will therefore be impacted.

I have also 3D modelled a basic enclosure which will be 3D printed at a later date. The tolerances and exact dimensions will be updated once I have the hardware. I also made a full assembly that shows an approximation of the pi, screen and buttons in the enclosure.

The pi plugs directly into the female headers on the display. The buttons will simply be connected to the pico via some small wires. This means that **no PCB is needed**. I have therefore created a simple wiring diagram in the form of an EasyEDA schematic, which can be found in this repository, and as an image below. 

## Images
**The ePaper display:**
![ePaper display](image.png)

**The enclosure:**
![alt text](image-1.png)

**The full assembly:**
<img width="496" height="344" alt="image" src="https://github.com/user-attachments/assets/909af2ea-8429-4289-8f64-9454f6f6558b" />
<img width="636" height="420" alt="image" src="https://github.com/user-attachments/assets/e679c94e-44b0-4d85-b756-2528cb473a26" />
<img width="514" height="325" alt="image" src="https://github.com/user-attachments/assets/a6e54c27-2c77-4575-ba05-75fe25c3b581" />


**Wiring diagram:**
<img width="939" height="547" alt="image" src="https://github.com/user-attachments/assets/0423e3fe-9d68-4b19-bf1c-8720d4ce9801" />
