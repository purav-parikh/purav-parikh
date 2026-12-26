[![Purav Parikh | Embedded systems and robotics at McMaster University. VoltSense simulation showing cell voltage recovering before current resumes.](voltsense.png)](https://github.com/purav-parikh/VoltSense)

I study engineering at **McMaster University** and founded **ByteForge PCs**, where I've built more than 20 custom computers around customers' budgets and workloads. My favorite part of embedded systems is figuring out how software should respond when hardware readings change.

[LinkedIn](https://www.linkedin.com/in/puravpar/) · [Project repositories](https://github.com/purav-parikh?tab=repositories) · B.Eng. expected 2030

## [VoltSense](https://github.com/purav-parikh/VoltSense) · EV battery simulator

**When a weak cell recovers, should the controller restart automatically?**

I built a 12-cell simulator to test decisions like this without connecting a real battery. Python sends readings to a C++ controller ten times a second. A browser dashboard lets you change a sensor reading and watch the controller respond.

In the trace above, cell 7 drops from **3.75 V to 3.50 V**. The pack still reads 44.75 V, but the 250 mV gap between cells exceeds the simulator's 200 mV limit. Current falls from 2 A to zero.

The interesting part comes next. The voltage recovers, yet current stays at zero. The controller remembers the trip until an operator resets it in idle and requests drive again.

**Desktop verification** · 87/87 assertions passed, plus six edge-case tests. In 10 normal and 10 fault-injection trials, the simulation recorded no false or missed trips.

[View the dashboard](https://github.com/purav-parikh/VoltSense/blob/main/Trip.png) · [Read the C++ controller](https://github.com/purav-parikh/VoltSense/blob/main/controller.h) · [Inspect the test scenarios](https://github.com/purav-parikh/VoltSense/blob/main/suite.py)

## More projects

| Project | What I built |
| --- | --- |
| [Robotic Warehouse](https://github.com/purav-parikh/Robotic-Warehouse) | Designed and prototyped a servo-driven gripper in Autodesk Inventor. My Python workflow turns barcode scans into QArm movements, invoices and CSV records. The demo runs without a robot. |
| Laundry status monitor | Used an ESP32 and an MPU-6500 accelerometer to distinguish pauses from completed cycles. The monitor classified 19 of 20 tests correctly and sends a webhook when a cycle finishes. |
| [Engineering Computing](https://github.com/purav-parikh/Engineering-Computing) | Built a Mancala engine, a grid-based battle game and a branching adventure in Python. [Nine tests](https://github.com/purav-parikh/Engineering-Computing/blob/main/test_projects.py) cover board logic, movement and input handling. |

## Teaching and teamwork

- **South Milton Hackcup** · Taught Python to 250+ elementary students across 10+ schools and helped run a week-long hackathon for 500+ participants.
- **Electric vehicle team** · Compared battery configurations, ran 25 system tests and repaired wiring faults ahead of competition track runs.

[Connect with me on LinkedIn](https://www.linkedin.com/in/puravpar/)
