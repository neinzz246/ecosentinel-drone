# ecosentinel-drone


A Low-Cost Autonomous Solution for Coastal Oil Spill Response

Problem Statement

Oil spills pose a serious threat to marine ecosystems and coastal livelihoods. For example, the recent MSC ELSA 3 cargo ship incident in the Arabian Sea released oil and hazardous chemicals (such as calcium carbide) into the ocean.

Current cleanup methods are:

Expensive – unaffordable for smaller communities.

Slow to deploy – response delays increase ecological damage.

Inaccessible – large-scale equipment is not available locally.

There is an urgent need for localized, affordable, and rapid-response solutions.

Proposed Solution – EcoSentinel Drone

The EcoSentinel Drone is a floating hardware prototype that can autonomously or manually:

Detect oil

Disrupt slicks

Monitor chemical contamination

Modes of Operation

Manual Mode → Controlled via Bluetooth by the user.

Automatic Mode → Moves forward, detects oil/pH levels, performs its tasks, and returns automatically using a reversible DC motor.

Core Functions

Oil Detection → DIY IR sensor identifies oil films on the water.

Chemical Monitoring → pH sensor detects abnormal values due to contaminants.

Slick Disruption → Blade motor agitates the water, breaking oil slicks to accelerate natural degradation.

Water Sampling → Servo motor collects small samples for lab testing.

Navigation → Reversible DC motor with underwater propeller/paddle provides forward and return movement.

System Architecture / Tech Stack

Controller → Arduino Nano

Sensors → IR oil sensor, pH sensor

Motors → Reversible DC motor (movement), Surface blade motor (slick disruption), Servo motor (sample collection)

Communication → Bluetooth module

Power → Battery pack

Platform → Floating base (styrofoam or recycled plastic)

Modes → Manual (Bluetooth), Automatic (autonomous operation + return
