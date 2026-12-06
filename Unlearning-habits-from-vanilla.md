Building habits from vanilla will break your aircraft in Aero. Extensive changes will need to be done on your aircraft.

## Weight and shape

**Vanilla**: adding weight blocks in vanilla can help a plane hold speed or go faster. Shape doesn't really matter as the soupy air is unforgiving either way.

**Aero**: extra weight raises your takeoff speed and slows your climb. Build light, and use weight blocks only to move your center of mass. Hull shape matters in Aero. Flat noses and blunt tails add drag. Exposed parts like fixed landing gear and open bay doors also add drag, and merge-tool tricks do not bypass it. Retracting landing gear cuts drag. A smooth fuselage cuts drag near Mach 1.
The mod has been built with full XML support in mind. Use it to smooth out your fuselages to lower drag.

## Gliding and landings

![Shallow landing approach, flare, and touchdown](images/landing-approach.gif)

**Vanilla**: cutting throttle in vanilla slows your plane down fast. You can dive at a runway and cut power right before touchdown.

**Aero**: a clean plane in Aero glides far. Reduce throttle well before the runway, and use flaps or airbrakes to slow down. Near the ground, ground effect adds lift. If you come in too fast, the plane floats past the runway.

## Wings and stalls

![Airflow separating over a stalling wing](images/wing-stall.gif)

**Vanilla**: a lot of people would usually hide wing pieces and control fins inside the fuselage so a plane flies without changing its exterior. Vanilla wings produce peak lift at 0 degrees and keep lifting when pitched nose-down. They do not have a sharp stall.

**Aero**: remove hidden control fins, they're going to throw off your lift and balance. Mark your wings in the Aero wings workbench mode. Pick an aerofoil that fits the plane. Some lift better at low speed, and others keep drag low at high speed, reading is your best friend. 

Wings build lift as you pitch up and push down when pitched negative. Pull up too hard or fly too slow and the wings stall. Wing drop has killed hundreds or even thousands of pilots, don't become another casualty. The [[Flight debug screen]] highlights stalled lifting surfaces in red.

## Sub-grids

![Aircraft control surfaces moving with stick and rudder input](images/control-surfaces.gif)

**Vanilla**: avoid putting control surfaces on sub-grids because they straight up produce no lift

**Aero**: build moving ailerons, elevators, rudders, and flaps on moving sub-grids and mark them with a control role. You can still use vanilla control fins and rudders. Note that control roles don't actually have an effect on flight, they are for analysis only.

## Propellers and rotors

![Helicopter rotor tip condensation vortices](images/rotor-vortices.gif)

**Vanilla**: Running helicopter rotors at 50 to 60 RPS with a lot of gearbox step up with low collective is a common strategy to save fuel and go faster.

**Aero**: Helicopter rotors run around 4 to 8 RPS. Spinning them faster cuts lift and wastes engine power. Setting collective to max stalls the blades instead of adding thrust. Input your shaft speed in the rotor tab analysis window, it will tell you if the tip speed is close to transonic, and it will tell you the best collective/pitch setting for static thrust.

Visit [[Propellers and rotors]] for a more in-depth breakdown.

## Balance and gyros

![YF-16 accidental first flight roll oscillation](images/yf16-instability.gif)

**Vanilla**: usually removes instability and makes aircraft easier to fly for inexperienced players.

**Aero**: a vanilla gyro will not save an unbalanced plane. Keep your center of lift behind your center of mass. Write custom stability augmentation scripts, get better at flying or a combination of both. Gyros will not work that well on Aero's rotor model for helicopters, as mentioned previously try to avoid them unless you see that it's stable.

Turn off vanilla gyros and autopilots on your first test flights and make your seat's axis sensitives lower if you're finding yourself losing control.
