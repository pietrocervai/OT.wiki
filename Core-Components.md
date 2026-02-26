A SCADA system is made of different hardware and software components that work together to monitor and control industrial processes  

These components allow data to be collected, transmitted, processed, and controlled across the system.

---
## Remote Terminal Units (RTUs)

**RTUs** collect data from sensors and field devices

They:
- Get and store information
- Send data to the centra system (MTU)
- Receive control commands
- Execute instructions

RTUs are usually used in systems that cover large areas, like power grids or water distribution systems

---
## Programmable Logic Controllers (PLCs)
**PLCs** are small industrial computers used to directly control machines and processes

They:
- Read inputs from sensors (temperature, pressure, speed level, ect.)
- Process the data using programmable logic
- Send outputs to devices (start, stop, open, close, adjust speed)

PLCs can handle real-time control at the local level, while SCADA supervises the whole system


---
## Master Terminal Unit (MTU)

The **MTU** is the central control system of SCADA  
It usually includes a computer running SCADA software and network connections

The MTU:
- Communicates with RTUs and PLCs
- Processes incoming data
- Sends control commands
- Shares information with other systems

---
## Human-Machine Interface (HMI)

The **HMI** allows operators to interact with the SCADA system

Through the HMI, and operator can:
- Monitor machine inputs and outputs
- View real-time system status
- Trac performance indicators (KPIs)
- Control equipment

HMIs can be computer monitors, industrial touchscreens, tablets, or screens built into machines

---

## Communication Network
The communication network connects all components of the SCADA system

- Links RTUS, PLCs, and the MTU
- Transfers data in both directions
- Enables remote monitoring and control

Communication happens through:
- Fiber optic cables
- Twisted pair cables
- Wireless connections