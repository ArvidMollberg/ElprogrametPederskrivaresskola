wiring:
connect controller device to input. device is defined by its 4 small buttons. size of palm jet black, 3d printed structure. and an ethernet port on the bottem.
connect the lamp to the output port, lamp is defined by 7 lamps, and an ethernet port, white.
Swedish EU wall outlet power plug for a 50hz, 230rms, 325vp.

Ethernet ports will most likely destroy any device which is connected. do not attempt to plug into any other than the provided device. ethernet port outputs 24v which is above all ethernet port ratings and not any standard. it does not obey any com protocol and only is a power line. do not attempt to use in any other way than desribed by manual.

machine has a UI on the electronics box that comes with controller and lamp. UI describes the x amount of cycles between a step in operation when running.
when paused machine defaults to editing mode of program.
device supports only up to 16 insturctions in user runtime defined operation due to hardware limitations of logical modules ram hirarchy.
the letter I is arranged 7 of them in a row, theese are the editing UI resprentation of the lights induvidual lamps. use button 1 and 4 to navigate between the lamps.
use button 2 and 3 to make lamps turn on and off. During the operation of modifying memory UI interaction of editing buttons are locked down.
please avoid following: trying to turn off bits when they are already off this causes a bit shift which may be unwanted. avoid trying to turn off lamps when there are no lamps on at all. this will cause lamps to go into negative and may have unwanted behaviour during editing while execution is the same.
at the top of the editing UI user should be seeing a text saying "step:" describing which step of cycle user is on this is used to edit but also reflects the starting step when intialized due to editing step and cycle step is one in the same.
Hardware limitations keep machien from being able to remember user defiend executions between power cycles. 

control mappings for controller both editing and operation controls
left up: pause/run
left bottem: change modes(user must choose correct mode to be able to edit defined by a blink from lcd screen.)
right up: increase speed/step forward in editing
right down: lower speed

controller unit box window can be opened to access the editing panel.
fuses currently installed by default are 800ma rated for 350v slow triggers.
machine could pull above 1500ma due to capacitor array inside driver board charge but continous current above 800ma should be inspected by an authourity of proper ability to search for failures in a safe and controlled mannor.
if glass fuse has not tripped but machine refuses to turn on when plugged in. check the internal breakers if they have tripped advice is to look for a reason why. as machine should not be able to trigger breaks in any way during normal operation.

controller unit does contain 230v ac inside. do not open up box, without proper clearence.
during any operation designers are not responsble for any failure which are defined by designer as improper use.

manual is subject to change at anytime writers see fitt.

Om ljustaken ändå inte funkar så kan det vara pga en intärn säckring som går att byta.
Tech support: 072-443 19 63
