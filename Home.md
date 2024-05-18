Welcome to the ECE484Pinball_launcher wiki!

# Initial Proposal
This repository will hold the code for our ECE484 Pinball machine's launch control, using an electromagnetic launcher, controlled by a button for a single ball
and by Arduino to add multiple balls. The launcher's button will charge the capacitor to determine launch power when launched by the player. The Arduino will fire
at set power when multi-ball mode is activated. The ball will be moved into the rails or coil by a server controlled by the Arduino. Depending on development, there
will be a feed mechanism for multiple balls to be launched in a single game.

### ECE484Pinball_launcher

This repository holds the code for our ECE484 Pinball machine's launch control.
This project uses a solenoid controlled by an Arduino mega. The button on the machine is software debounced and is an active high button that sends a signal to the Arduino.
The Arduino is connected to a relay that allows it to control the solenoid, as the solenoid is driven by 36v. The solenoid being driven by the Arduino allows for greater functionality,
such as multi-ball mode, that can be automatically trigger by playfield conditions.

# [Launcher Demo] (https://youtube.com/shorts/ulTyZygVoAk?feature=share)
# Launcher Construction
The pinball launcher solenoid is controlled by the Arduino. The Arduino is wired to a simple push button, to receive user input. 
The Arduino drives the solenoid by toggling a normally closed relay to control the flow of 36v of power. The solenoid is wired on the open side
of the relay with a diode wired in reverse to dissipate voltage spikes and circuit protection.

The diodes used: 1N4148 DO-35
The relay used: SRD-05VDC-SL-C
The solenoid used: 1568-1579-ND


## Solenoid Mounting

The solenoid is mounted to the machine to prevent loss of energy when actuating to ensure maximum transfer of energy to the ball
![IMG_20240516_131806796](https://github.com/Ohun007/ECE484Pinball_launcher/assets/153228473/11957cf0-fc37-4995-9282-3bbe3e72e679)

Image of the top of the board, showing the mounting and alignment of the solenoid


![IMG_20240516_131059708](https://github.com/Ohun007/ECE484Pinball_launcher/assets/153228473/5fe238cf-a41e-4960-b39f-7a4db175b52b)

Underside of the board, showing the mounting of the solenoid

## Circuit Wiring

The solenoid is controlled by the Arduino through a relay. The relay has GND, 5V, and a signal pin connected to the Arduino. The Arduino receives a signal from the launcher button to the front, and is capable of receiving input from the playfield. When the Arduino receives a signal, it
sends the relay a signal changing the normally open to closed, completing the circuit. The solenoid is wired after the relay's normally open connection, and has a diode running reverse across the solenoids connectors to protect the circuit when firing.


![IMG_20240516_131105296](https://github.com/Ohun007/ECE484Pinball_launcher/assets/153228473/00504e72-bdec-4b0e-92a5-bf549a063bfd)

Image of the relay connected to the solenoid and the diode.