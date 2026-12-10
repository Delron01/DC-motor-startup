# DC Motor start-up
A simulation of DC motor start-up in Python, used to choose a starting resistor that keeps the current within a safe limit. This was a semester project, developed as a team with my colleagues (see [contributors](#Contributors)).
--
#### DC motor turns electrical energy into mechanical energy. Its armature is fed by a DC source, and it behaves like a resistor in series with an inductor. When the motor turns, it generates a back EMF, E, which opposes the supply voltage. The back EMF is what limits the current in normal operation. The problem appears at start-up. When the motor is switched on, the rotor is at rest, so ω = 0 and E = 0. Only the small armature resistance limits the current. With V = 220 V, the current tends toward V/Rₐ = 440 A, which is about 17 times the rated current of 25.7 A. The inductance delays the rise, but the simulated peak is still 275 A, about 10.7 times the rated current. That level of current can overheat and damage the winding and commutator, and it can overload the supply. The usual fix is a starting resistor Rₛₜ in series with the armature. It reduces the current during the start. It is then short-circuited once the motor has gained speed and the back-EMF has grown. The design question is: how large must Rₛₜ be so the starting current stays acceptable, and what happens at the moments the resistor is removed and the load is applied?

#### This project models the motor as a first-order system in the armature current and angular speed, simulates the start-up, and determines the starting resistor Rst needed to limit the peak current to the rated one. 

### Contributors
This work was completed as a semester project by a team of 5.
1. Delron T Hwingwiri
2. Takudzwa Mutashu
3. Mitchell Bhebhe
4. Simbarashe Kamwara
5. Morris L Ntini
