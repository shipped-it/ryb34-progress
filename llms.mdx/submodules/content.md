# Submodules (/submodules)





## S1 Heartbeat [#s1-heartbeat]

Extracts heart rate from the LED signal; conditions its own signal before sending.

Chosen design: a light sensor plus a hardware Schmitt trigger, with the edge timing done in C. Schematics and the option comparison are in Section 3.1.

Status: Design written by the owners, merged in v1.9

## S2 Crying [#s2-crying]

Detects and filters cry level from the microphone signal.

Chosen design: a small op-amp front end on the breadboard, band filtering and loudness computed in software. The spectral analysis, schematics, LTspice checks and the bench iterations with measured values are in Section 3.2.

Status: Design written by the owners, merged in v1.9; bench iterations and measured metrics added in v2.0

## S3 Decision [#s3-decision]

Fuses the two processed values into a (frequency, amplitude) decision; timestamps both inputs so misalignment shows on the LCD.

S3 has no analog front end: it reads the two boards, decides, and drives its own LCD. The stress matrix and the option comparison are in Section 3.3.

Status: Design written and complete (v1.7, unchanged in v1.9)

## S4 Motor drivers [#s4-motor-drivers]

Converts the (F, A) decision into two 1 kHz PWM signals on the motor-control connections; cradle supplies motor power.

Chosen design: two hardware PWM channels in the programmable logic, plus a 12 V low-side MOSFET output stage tested on the bench (configuration 3 of the three investigated). The output-stage comparison, duty mapping and preliminary tests are in Section 3.4.

Status: Design written by the owners, merged in v1.9; output-stage bench comparison and tests added in v2.0
