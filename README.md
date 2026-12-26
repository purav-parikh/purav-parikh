[![Purav Parikh | Embedded systems and robotics at McMaster University. VoltSense simulation showing cell voltage recovering before current resumes.](voltsense.png)](https://purav-parikh.github.io/puravparikhh.github.io/replay.html)

I study engineering at **McMaster University** and founded **ByteForge PCs**, where I’ve built 20+ custom computers. I’m interested in how embedded systems respond when a sensor reading changes or a mechanism slips.

[Portfolio](https://purav-parikh.github.io/puravparikhh.github.io/) · [LinkedIn](https://www.linkedin.com/in/puravpar/) · [Contact](https://purav-parikh.github.io/puravparikhh.github.io/#contact) · B.Eng. expected 2030

## [VoltSense](https://github.com/purav-parikh/VoltSense) · C++ and Python

**Should a battery controller restart as soon as a weak cell recovers?**

[**Run the interactive replay**](https://purav-parikh.github.io/puravparikhh.github.io/replay.html) · [Controller](https://github.com/purav-parikh/VoltSense/blob/main/controller.h) · [Test scenarios](https://github.com/purav-parikh/VoltSense/blob/main/suite.py)

Choose **Weak cell**, then **Restored**. The voltage recovers, but current stays at zero. My controller keeps the fault latched until an idle reset and a separate drive command.

The Python model simulates 12 cells at 10 Hz. The desktop build passed **87 assertions and six edge-case tests**.

## [Robotic warehouse](https://github.com/purav-parikh/Robotic-Warehouse) · QArm, Inventor and Python

[**Watch the 70-second lab test**](https://purav-parikh.github.io/puravparikhh.github.io/gripper.html#lab) · [Explore the mechanism](https://purav-parikh.github.io/puravparikhh.github.io/gripper.html#story) · [Order processing](https://github.com/purav-parikh/Robotic-Warehouse/blob/main/warehouse.py)

<a href="https://purav-parikh.github.io/puravparikhh.github.io/gripper.html#lab"><img src="https://purav-parikh.github.io/puravparikhh.github.io/grip.jpg" width="36%" alt="Rack-and-pinion gripper holding a rigid die"></a> <a href="https://purav-parikh.github.io/puravparikhh.github.io/gripper.html#lab"><img src="https://purav-parikh.github.io/puravparikhh.github.io/sponge.jpg" width="36%" alt="The same gripper picking up a soft sponge"></a>

Our team used one servo to move two fingers around objects as different as a rigid die and a soft sponge. I produced the dimensioned drawings and wrote the Python checkout function that calculates totals and records orders across sessions.

## Other work

- **[Laundry monitor](https://purav-parikh.github.io/puravparikhh.github.io/#projects)** · An ESP32 reads an MPU-6500 accelerometer to distinguish a pause from the end of a wash. The monitor classified 19 of 20 test cycles correctly.
- **[Engineering computing](https://github.com/purav-parikh/Engineering-Computing)** · Three Python games and [nine tests](https://github.com/purav-parikh/Engineering-Computing/blob/main/test_projects.py), including 120 Mancala moves that check for lost tokens.
- **[Teaching and teamwork](https://purav-parikh.github.io/puravparikhh.github.io/#experience)** · I taught Python to 250+ students across 10+ schools and ran 25 system tests with my electric vehicle team.
