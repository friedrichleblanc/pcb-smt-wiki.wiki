## What is a PCB?

PCB is abbreviation for Printed Circuit Board. It is the "_green thing_" in almost all consumer electronics. 

Function of PCB is to hold electronic components and connect them electronically. Besides green color they can be in different colors depending on [solder mask](https://github.com/friedrichleblanc/pcb-smt-wiki/wiki/solder-mask).

<img width="270" height="270" alt="image" src="https://github.com/user-attachments/assets/e5dd13c5-9410-4874-bb20-f8c409805b06" />


pcb of remote.

## Brief History of PCB

Before the invention of the PCB, engineers had to connect every component by hand using wires. It was a very hard and messy process. Then in the 20th century engineers started to experiment in order to make something easier to handle and more efficient which led to early foundation of development of modern PCBs.

**in 1903**, a German inventor named Albert Hanson was working on telephone systems which were nightmare due to tangles wires. He thought why instead of using wires, let's use flat strips of metal stuck onto a flat board. He got patent for exactly this and for the version that uses multiple layers stacked on top of each other. This genius man had another spectacular idea! Drilling holes through the board to connect the top and bottom layers. In the future chapters we will understand why he was so visionary. However, sad part is nobody could build it yet due to the manufacturing technology being not advanced enough to turn this idea into reality, so invention stayed on dusty papers for years.

<img width="450" height="350" alt="image" src="https://github.com/user-attachments/assets/77d1623a-11f4-4245-b1c5-ff19da1fd308" /> 
<img width="250" height="350" alt="image" src="https://github.com/user-attachments/assets/fd45cdf1-7cb0-4273-940d-89e8125a4847" />

*Albert Hanson's original 1903 patent drawing (left) and Albert Hanson himself (right)*

**in 1930s**, an Austrian engineer named Paul Eisler was working with Radios in Britain. Tangled wires were nightmare in Radios exactly like Albert Hanson faced while working on Telephones. He had a genius opinion: what if we could print electrical connections onto a flat board (just like printing ink) on paper instead of wiring everything by hand. He built first real working PCB and used it inside a radio set.
Sadly, he could never see him being called Father of the PCB.

<img width="300" height="350" alt="image" src="https://github.com/user-attachments/assets/3d12e804-4377-4963-b6b6-3468d55cd550" />

*Source: LinkedIn*

**By the 1940s**, the US military was mass producing PCBs for the World War II. This was the first time PCBs were manufactured at a massive scale. **After 1945**, all that experience and manufacturing knowledge didn't disappear. **In 1948**, the United States officially released PCB technology for commercial use which made PCBs to enter everyday life. One of the first commercial product was **Motorola home radio** and [Hallirafters clock-radio](https://antiqueradio.org/halli11.htm).

**Through 1950s and 1960s**, PCBs started appearing in everyday electronics like TVs. The standard method at the time was [through-hole technology](url).Components had metal legs which pushed through drilled holes in the board and soldered on the other side.It worked okay but required a lot of manual work.

**In the 1980s**, the Industry was revolutionized by [Surface-Mount Technology](url) . Rather than pushing legs in to drilled holes, components were placed directly onto the surface of the board. This made electronics smaller, cheaper and faster to produce. Mobile phones, computers, and electronic devices we use today would not exist without SMT.

**Today** most PCBs differ a lot from what Paul Eisler's PCBs. Today even elementary PCB can have more than 12 layers stacked on each other and components so tiny that you can't even see with naked eye. Manufacturing has become so affordable that you can order a PCB for a few bucks and have it in your door in a week. What once required military budget to research, now has become accessible to students and hobbyists.

I believe that the PCB is one of the most important inventions in the history of electronics, and it is quite fascinating to see how much progress we had in past century- from flat metal strips on a board to the satellites.

## Types of PCBs

###  Single Layer PCB 

It consists only one copper layer on one side of the board, on the other side plain FR4 and no copper. All components and traces are places on the same side thus traces have limitations in design because they can't cross each other. It is mainly used in calculators, simple power supplies, LED lights, cheap toys and etc. Costwise it is cheapest PCB to manufacture.

###  Double Layer PCB 
 
This time it has copper on the both sides of the board. Two side connect through vias. Because traces can cross by using both sides, we have oppurtunity to create more flexible design. It is most common PCB type, used in [Arduino](https://www.arduino.cc/) boards, simple consumer electronics, and industrial controls. Slightly more expensive than single layer but still quite affordable


###  Multi Layer PCB

This type of PCB has 4, 6, 8 or more copper layers stacked and laminated together. Boards communicate with each other using vias, blind vias , and buried vias. We need Multi Layer PCB because when have complicated designes and two layers are not enough. Outer layers are used for signals and inner layers usually dedicated to power and ground in order to have cleaner power delivery, less noise, better signal integrity.  It is used in smartphones, laptops, GPUs, CPUs, anything complex and needs to be compact. Cost is significantly more expensive than Single and Double layer, and price increases by the layer count.

### Flexible PCB

This type of PCB can bend and flex without snapping. It is made of [ployimide](https://en.wikipedia.org/wiki/Polyimide) (flexible plastic material) instead of FR4. We need Flexible PCBs because some products need electronics in curved spaces where a rigid board can't fit. Flexible PCBs are used in smartphone cameras, laptop hinges, medical devices.

### Rigid-Flex PCB

Rigid-Flex PCBs combine both rigid and flexible sections in one single board. Rigid part holds 







