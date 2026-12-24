Tennis ball launcher: tilt and ball-feed mechanisms

These are the visualNastran models of two mechanisms from our tennis ball launcher. We made them for the MMU466 Computational Multibody Dynamics term project at Hacettepe University.

We know how we want each mechanism to move, so we prescribe that motion. The simulation then gives us the force or torque it takes.

Hanifi Bilecen

Files
File	Contents
tilt_v2.WM3	Tilt axis: a hinged launcher head raised by two lead screws
mbdfem.WM3	Ball-feed pusher: a servo-driven crank and connecting rod, with stress results

You need visualNastran Desktop (4D) to open them. It is old software, so we ran it on Windows XP in VirtualBox.

Tilt axis

The launcher head sits on two hinges at its base. There is a screw on each side. As the nuts climb, they push the frame up through a pin and a carriage that slides along the lower beam.

The screws travel 150 mm in 5 s, which tilts the head from 0 to 35.9°. We used a fifth-order polynomial for the motion so the head doesn't start or stop with a jerk. Speed peaks at about 56 mm/s.

Our first version drove both screws with the same prescribed motion. That overconstrains the model, and the load jumped from one screw to the other partway through. So now only the left screw is driven by motion. The right one applies a force equal to half of the total screw load.

Result	Value
Largest force per screw	55 N, at the start
Force per hinge at full tilt	55 N
Screw force at full tilt	below 1 N

The last number looks odd at first, but at full tilt the centre of mass is almost directly above the hinges. The screws have very little left to carry.

We also checked the screw force by hand with a static calculation:

Time (s)	Hand calculation (N per screw)	visualNastran (N per screw)
0	54.3	55
2	34.1	about 34
3	12.3	about 12

Press Run to start it. It won't stop by itself, so stop it after 5 s. You will see a warning that an applied force depends on a constraint force. That is the load-sharing formula on the right screw, and you can ignore it.

Ball-feed pusher

Our machine currently moves the pusher with a slotted servo arm. Here we tried a crank and connecting rod instead, so treat this model as a proposal and not as the machine we have now.

Input	Value
Crank radius	42.5 mm
Connecting rod length	100 mm
Pusher stroke	85 mm
Servo rotation	180° in 1 s, fifth-order motion law
Resistance on the ball	30 N, applied from 0.63 s to 0.68 s and then held

The servo torque peaks at 0.96 N·m. This happens at 0.68 s, right when the resistance reaches its full value, and our hand calculation gives the same peak.

The file is saved with the stresses solved at that moment. Type 68 in the Frame box to see them.

We solved the crank and the rod separately as static models too. Those files are not in this repository, but the results were:

Part	Maximum von Mises stress
Crank	12.9 MPa
Connecting rod	1.55 MPa

If we take 240 MPa as the yield strength of aluminium, the crank has a safety factor of about 18.

One thing to watch: at frame 68 the "Max. Value" label reads about 121 MPa. That is at the tip of the servo shaft, where the model applies the motor torque. Don't use it as the stress in the crank.

Assumptions
Parts are rigid while the mechanism moves. Stresses are solved separately at the chosen frame.
There is no friction.
In the tilt model we put the whole mass of the head (10.8 kg) at one point, so its moment of inertia is missing.
We left out the recoil from launching a ball.
