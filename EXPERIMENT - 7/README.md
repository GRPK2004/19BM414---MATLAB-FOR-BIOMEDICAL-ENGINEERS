## EXPERIMENT 7: Blood Pressure Regulation Models

## AIM:
  To simulate simplified negative-feedback regulation of blood pressure and study disturbance rejection.

## INPUT:
  No external dataset is required. Inputs are reference BP, initial BP, controller gain, time constant and
  disturbance.

## INPUT FILE/PARAMETERS:
  File name/model: MATLAB variables

## THEORY / PRINCIPLE:
  A feedback controller compares measured pressure with a desired reference. The controller produces a
  compensatory signal. A temporary disturbance demonstrates how the closed loop responds and returns
  toward the reference.

## PROCESSING FLOWCHART:
<img width="1600" height="448" alt="WhatsApp Image 2026-12-03 at 11 05 12 AM" src="https://github.com/user-attachments/assets/b5dec6da-0530-4787-8dbc-4a6c243dba74" />

## PROCEDURE:
1. Set reference and initial pressure.
2. Create a temporary disturbance.
3. Calculate pressure error.
4. Generate a proportional control signal.
5. Simulate the physiological plant.
6. Plot reference and controlled pressure.
7. Compare several controller gains.

## OBSERVATIONS:

1. Reference BP = 100.0 mmHg
2. Controller gain = 2.00
3. Minimum pressure during disturbance = 95.01 mmHg
4. Final pressure = 100.0 mmHg

## RESULT:
  The experiment was performed successfully using MATLAB. The input was processed according to the
  stated method and the expected biomedical output was obtained.
