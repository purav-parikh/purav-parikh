[![Purav Parikh | Embedded systems and robotics at McMaster University. VoltSense simulation showing cell voltage recovering before current resumes.](voltsense.png)](https://purav-parikh.github.io/puravparikhh.github.io/replay.html)

I'm a **McMaster Engineering student** and the founder of **ByteForge PCs**. I've built 20+ custom computers. These days I'm interested in how embedded software handles unreliable sensor readings.

[Portfolio](https://purav-parikh.github.io/puravparikhh.github.io/) · [LinkedIn](https://www.linkedin.com/in/puravpar/) · B.Eng. expected 2030

## [VoltSense](https://github.com/purav-parikh/VoltSense) · EV battery simulator

**When a weak cell recovers, should the controller restart automatically?**

[**Try the recorded simulation →**](https://purav-parikh.github.io/puravparikhh.github.io/replay.html) Select **Weak cell**, then **Restored**. Watch the current stay at zero even after cell 7 returns to 3.75 V.

I built a Python model that sends 12 cell readings to a C++ controller at 10 Hz. A 250 mV gap trips the controller's 200 mV limit. It remembers the fault until an idle reset, then waits for a separate drive command.

The desktop simulation passed **87/87 assertions and six edge-case tests**. [Controller](https://github.com/purav-parikh/VoltSense/blob/main/controller.h) · [Test scenarios](https://github.com/purav-parikh/VoltSense/blob/main/suite.py)

## More projects

| Project | What I worked on |
| --- | --- |
| [Robotic warehouse](https://purav-parikh.github.io/puravparikhh.github.io/gripper.html) | Produced dimensioned drawings for our team's rack-and-pinion gripper and wrote the [Python checkout function](https://github.com/purav-parikh/Robotic-Warehouse/blob/main/warehouse.py). The interactive case study explains why five earlier pickups were hard to repeat. |
| [Laundry status monitor](https://purav-parikh.github.io/puravparikhh.github.io/#projects) | Used an ESP32 and MPU-6500 accelerometer to tell a pause from the end of a wash. The monitor classified 19 of 20 test cycles correctly and sends a webhook notification. |
| [Engineering computing](https://github.com/purav-parikh/Engineering-Computing) | Built three Python games and added [nine tests](https://github.com/purav-parikh/Engineering-Computing/blob/main/test_projects.py), including 120 Mancala moves that check whether every token stays accounted for. |

## Teaching and teamwork

I taught Python to **250+ students** across 10+ schools through South Milton Hackcup. On our electric vehicle team, I compared battery configurations, ran 25 system tests and repaired wiring faults before competition.

[Experience](https://purav-parikh.github.io/puravparikhh.github.io/#experience) · [Get in touch](https://purav-parikh.github.io/puravparikhh.github.io/#contact)
