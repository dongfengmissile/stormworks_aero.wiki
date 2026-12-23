This guide will walk you through converting the preset helicopter to fly properly in Aero. Helicopters are usually a lot faster to convert than fixed-wing aircraft.

### 1. Check the center of mass and stability

![Preset helicopter mast and center of mass](images/heli-com.jpg)

Check where the center of mass sits before changing anything. On the preset helicopter, the center of mass is already directly below the rotor mast.

![Preset helicopter stability](images/heli-stability.png)<br>
*Stability analysis is mostly meant for fixed-wing aircraft, so it may not reflect helicopter behavior accurately*

Running a stability analysis (F7 -> Stability), we find that the helicopter has a low roll moment of inertia and has a nose-up tendency. The low roll inertia means that the craft could be unstable in the roll axis, which could lead to oscillations. This can be fixed by spreading the weight to the outer extremities of the craft, but we won't bother for this walkthrough as the already present gyro does a good job.

As a side note, the stability analysis window may look intimidating, but reading the tooltips by hovering over the numbers can make it easier to understand. You can also just figure out the craft's stability in flight tests. It's not necessary to use this window, it just makes the process a lot faster.

![Rotor mast tilt](images/mast-tilt.png)<br>
*Visit [[Propellers and rotors]] for a more in-depth breakdown of the settings*

The nose-up tendency can be easily fixed by angling the rotor's mast forward (this isn't reflected in the analysis window for now, sadly). This makes the center of thrust go behind the center of mass, which is beneficial to stability and will create a nose-down pitching moment, but will be destabilizing in a hover.

### 2. Step down the main rotor speed

The preset helicopter has a 3:1 gearbox stepping up the engine speed, which makes the main rotor spin too fast, past supersonic tip speeds.

Move the gearbox so that it only steps up the tail rotor's speed, leaving the main rotor and engine spinning at the same speed.

### 3. Tune the rotors

![Main rotor shaft RPS](images/shaft-rps.png)<br>
*Available in the F9 debug menu*

Since the preset helicopter has no PID controlling the engine, I had to spawn the craft to find what the shaft speed is with no load on the rotor.

![Tip mach speeds](images/rotor-tip-mach.png)<br>
*The engine will slow down as load is applied on the system, so in reality the shaft speed will be somewhere around 6-8 RPS.*

Inputting the values in the rotor analysis window (F7 -> Rotors), we find that both rotors' blade tip speeds are below Mach 0.8, which is fine.

If the helicopter you're converting has a tip speed above Mach 0.8, simply reduce shaft speed or reduce the blade's length until the tip speed is below Mach 0.8. You can widen the blades if you want to gain back the lost thrust, at the cost of more load on the engine and more drag.

Clamp your main and tail rotors' maximum collective to somewhere around the best pitch value. Anything higher just reduces efficiency and increases the load on the engine.<br> *(large simplification for this guide, not true in some cases)*

### 4. Optional, yet highly recommended

<img width="280" height="450" alt="Vertical stabilizer marking" src="images/wing-marking.png" />

Mark the small vertical stabilizers the preset helicopter comes with. This will improve directional stability once you have some airspeed, reducing the work the tail rotor has to do.

### 5. Test flight findings

![Test flight](images/test-flight.png)

Flying the preset helicopter after the changes, one of the first things that was noticed was that the gyro was making the collective oscillate heavily, so I connected it straight to the pilot's seat for direct control. I also:
* Increased the gyro's damping to make the helicopter easier to fly
* Disconnected the tail rotor from the angular velocity bound PID and connected it directly to the gyro
* Clamped the rotors' collectives to the recommended values and made the collective sticky instead of reset

### 6. Conclusion

With the rotor speeds in check, the mast tilted slightly forward, and the collective clamped and wired for direct control, the preset helicopter flies cleanly in Aero without fighting the controls. Most vanilla helicopters need the same few tweaks, depending on the airframe's quirks.

Avoid sudden collective changes or erratic maneuvers on larger helicopters, as they can stall the blades and cause a crash!