This project is aimed at recreating the TEAC RC 204 remote control unit. [history about the unit] 

It seems they are using the suggested application for the remote chip U61 (LB1475M) it is the second one (sample application circuit 2) the same 4.7k resistor as an input to the voltage divider is both the schematic and reference circuit.

The remote control is a passive unit. It essentially sets up a voltage divider with the internal chip which is a multi-level comparator. The output voltage is Vref and should be about 6.3V when measuring at the remote socket.

For the record function the remote record switch emulates the rec button on the keyboard pcb and justs shorts it to ground.

When no button is pressed the input voltage stays at VR0 (open sicruit) when a function is selected the input voltage drops and the function is defined if it drops below a set threshold with respect to the VR0 pin.

To enable a function both an enable and the threshold level must be met. The enable signal is on only if the voltage drops below Vref (at the comperator not Vref and the chip) in the example 7.2V.