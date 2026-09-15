\# Floating Pump Sequencing



\## Overview



This project implements a three-pump floating-master sequencing system using ladder logic in Siemens TIA Portal. The control logic automatically determines which pumps should run as demand increases or decreases while rotating pump priority to distribute operation among the three pumps.



The project was implemented and tested on a Siemens S7-1200 PLC. LEDs connected on a breadboard were used to represent the three pump outputs during physical testing.



\## System Requirements



The system controls three pumps (P1, P2, and P3) according to the following requirements:



\- At least one pump operates when there is demand.

\- Increasing demand adds another pump to the active sequence.

\- Decreasing demand removes a pump from the active sequence.

\- Pumps initially enter operation in the sequence P1 → P2 → P3.

\- Pump priority rotates as pumps are added and removed rather than always giving the same pump priority.

\- The sequencing logic maintains information about pump operating order to determine which pump should be removed when demand decreases.



\## Controls



Two control inputs are used to simulate changes in system demand:



\- \*\*More\*\* – increases the number of pumps required.

\- \*\*Less\*\* – decreases the number of pumps required.



One-shot logic is used so that a single control action produces one change in demand rather than repeatedly changing the pump state while an input remains active.



\## Implementation



\- Siemens S7-1200 PLC

\- Siemens TIA Portal V17

\- Ladder Logic (LAD)

\- Three-pump floating-master sequencing

\- One-shot/pulse logic

\- State and sequencing logic

\- Physical output testing using LEDs on a breadboard



\## Testing



The ladder logic was downloaded to a physical Siemens S7-1200 PLC. Three LEDs connected to the PLC outputs were used to represent the three pumps.



The system was tested through multiple More and Less input sequences to verify that pumps were added and removed according to the sequencing logic and that the floating-master behavior operated correctly.



\## Screenshots



## Ladder Logic Screenshots

The following screenshots show representative sections of the ladder logic. Because the complete ladder program spans multiple networks, only the major control and sequencing sections are shown here. The complete implementation is available in the TIA Portal project included in this repository.

### Program Inputs and Outputs

![Program Inputs and Outputs](screenshots/program-input-out.png)

### Pump Turn-On Control Logic

![Pump Turn-On Control Logic](screenshots/pump-turn-on-control-logic.png)

### Pump Turn-Off Control Logic

![Pump Turn-Off Control Logic](screenshots/pump-turnoff-control-logic.png)



\## Project Files



The repository contains the Siemens TIA Portal V17 project used to implement and test the pump sequencing system.

