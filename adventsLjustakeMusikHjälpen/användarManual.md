Wiring: connect the handheld controller to the input port. The device is defined by its 4 small buttons: palm-sized, jet black, a 3D-printed structure, with an ethernet port on the bottom. Connect the lamp to the output port. The lamp is defined by its 7 lamps and an ethernet port, and is white. Swedish EU wall outlet power plug for 50 Hz, 230 V RMS, 325 V peak.

Warning: ethernet ports will most likely destroy any foreign device which is connected. Do not attempt to connect anything other than the provided devices. The ethernet port outputs 24 V, which exceeds all ethernet port ratings and conforms to no standard. It does not obey any communication protocol and is solely a power line. Do not attempt to utilise it in any manner other than described by this manual.

The machine has a UI on the electronics box (the enclosure) that accompanies the handheld controller and lamp. The UI indicates the number of cycles between steps in operation while running. When paused, the machine defaults to program-editing mode. The device supports only up to 16 instructions in a user-defined runtime operation, owing to hardware limitations of the logic module's RAM hierarchy. The letters "I", 7 arranged in a row, are the editing UI representation of the lamp's individual lamps. Use controller unit buttons 1 and 4 to navigate between the lamps, and buttons 2 and 3 to switch them on and off. While memory is being modified, the editing buttons are locked. Please avoid the following: attempting to turn off bits which are already off, as this causes a bit shift which may be undesirable; and attempting to turn off lamps when none are on, as this will cause the value to go negative and may produce unwanted behaviour during editing, while execution remains the same. At the top of the editing UI, the user should see the text "Step:", describing which step of the cycle the user is on. This is used for editing, but also reflects the starting step upon initialisation, as the editing step and cycle step are one and the same. Hardware limitations prevent the machine from retaining user-defined executions between power cycles.

Handheld controller mappings, for both editing and operation:

Left upper: pause/run
Left lower: change modes (the user must select the correct mode to be able to edit, signified by a blink of the LCD screen)
Right upper: increase speed / step forward in editing
Right lower: decrease speed

The electronics box window can be opened to access the editing panel. A plastic guard shields the user from 230 V, leaving only the interactive buttons exposed. The fuses installed by default are 800 mA, rated for 350 V, slow-blow. The machine may draw above 1500 mA while the driver board's capacitor array charges, but continuous current above 800 mA should be inspected by an authority with the proper ability to search for failures in a safe and controlled manner. If the glass fuse has not tripped but the machine refuses to turn on when plugged in, check whether the internal breakers have tripped. It is advised to ascertain the cause, as the machine should not be able to trip breakers in any way during normal operation.

Danger: the electronics box contains 230 V AC. Do not open the box without proper clearance. The designers are not responsible for any failure arising from what they define as improper use.
Tech support: 072-443 19 63
