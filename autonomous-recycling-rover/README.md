# Autonomous recycling rover

A small rover that drives around on its own, finds painted steel washers, checks their color, picks up the ones that match its team color with an electromagnet, and carries them to the matching bin. Cedric Fuentes and I built it for ECE 3331 (Robotics Project Lab) at Texas Tech in Fall 2026.

Everything runs on a Raspberry Pi Pico in MicroPython, powered by a single 9.6 V battery pack. We weren't allowed to use premade motor drivers or logic chips, so the H-bridges and the overcurrent protection are built from discrete parts.

Joshua Culbert, EE at Texas Tech

![The rover](images/rover.jpg)

*The lead-screw lift is in the middle. The electromagnet head and the metal sensor are on the front, and the IR receiver is up on the mast at the back.*

## Who did what

- **Me:** metal and color sensing, the servo-flip electromagnet pickup, the lift, soldering the comparator board, integrating everything onto one Pico, and the CAD (FreeCAD)
- **Cedric:** the three H-bridges and the navigation sensors (ultrasonics, IR receiver, tape sensor)

## How it works

1. **Find a washer.** The rover drives forward until an inductive proximity sensor picks up metal. That trips an interrupt that cuts the wheels right away.
2. **Check the color.** A TCS3200 color sensor reads the washer. Raw RGB wasn't reliable under different lighting, so the readings are normalized to a sheet of white paper and converted to hue, saturation and lightness. It needs a few matching readings in a row before it counts as a match.
3. **Pick it up.** A servo flips the head over so the electromagnet sits on the washer. The magnet is switched by a single IRLZ44N MOSFET on the low side, and the coil measures 68 Ω, so it pulls about 140 mA from the battery. A lead screw driven by a third H-bridge then lifts it.
4. **Find the bin.** The rover spins in place listening for its team's IR beacon on a TSOP38238 receiver. Once it locks on, it drives toward it, and front ultrasonic sensors handle the last bit of the approach.
5. **Drop it.** It turns the magnet off and shakes the servo to make sure the washer falls off.

Before the color sensor went on the rover, I tested it at a fixed height over paper samples of each color. That's where I figured out RGB wasn't going to work and switched to HSL.

![Color sensor test rig](images/color-sensor-test.jpg)

The team color is picked with a button: one, two or three presses for magenta, yellow or cyan. That way it runs without a laptop plugged in.

I modeled the whole rover in FreeCAD.

![Full rover assembly in FreeCAD](images/cad-assembly.png)

*Side, angled and front views of the full assembly.*

![Pickup mechanism and the printed parts](images/pickup-mechanism.png)

*The pickup head and lift up close, with some of the parts I designed in FreeCAD and 3D printed.*

The flip mechanism took two tries. The first version didn't have enough clearance, so I redesigned these parts and reprinted them: the servo bracket, the hub that mounts to the servo horn, and a mounting ring.

![Revised flip mechanism parts](images/flip-mechanism-rev2.png)

## Power and motor drive

The 9.6 V pack feeds everything. A 5 V buck converter runs the H-bridge motor rail, the battery rail runs the proximity sensor and the electromagnet, and the sensors run on 3.3 V.

Each H-bridge uses 2 P-channel and 4 N-channel MOSFETs. Two drive the rear wheels and one drives the lift. There are two swivel casters up front, and rubber bands on the drive wheels for grip on carpet.

For overcurrent protection, each wheel bridge has a 0.22 Ω shunt feeding a two-channel LM393 comparator. If either one trips, a hardware interrupt kills the motors. It ignores the first half second after startup so the inrush current doesn't set it off.

The comparator is the class's standard comparator module, designed by our instructor Dylan Tarter. I soldered it. The pot sets the trip threshold, and each output has an LED, which made it easy to see when it tripped while tuning.

![Comparator module, front and back](images/comparator-module.jpg)

## How it went

Not everything worked, so here's what actually happened.

In testing it found washers, read the color correctly and picked them up. It never found the bin, though. The beacon search worked when the rover was sitting still and fell apart once it was moving.

At the graded demo it detected the washer but drove past it before the color sensor got over it. After the metal detector trips, the rover keeps driving for a short fixed time to line the color sensor up, and on the demo room's carpet at that wheel speed it went too far. The overcurrent cutoff and the tape sensor both worked.

We came in at $219.86 of a $300 budget.

## What I'd change next time

- Put encoders on the wheels and move a measured distance after detecting metal, instead of driving for a fixed time. A timed move changes with the floor and the battery voltage.
- Test the beacon search while the rover is actually driving, early on. Most of our bugs only showed up once everything was running together.
- Solder the H-bridges onto perfboard. The breadboard version had loose connections and shorts we kept chasing.
- Use bigger casters, or drop them. They kept getting stuck on carpet.
- Calibrate the color sensor in the room where it'll run. We had to redo it on demo day.

## Files

<!-- adjust these to match what you upload -->
- `firmware/` MicroPython code. `auto_pickup.py` is the main program, and the other files are single-part test scripts (motors, lift, magnet, servo, color calibration, beacon).
- `cad/` FreeCAD files and STLs for the printed parts
- `docs/` final report and presentation
- `images/` photos and CAD screenshots
