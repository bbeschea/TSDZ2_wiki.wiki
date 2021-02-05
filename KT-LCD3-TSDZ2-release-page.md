#KT LCD3 release page for opensource TSDZ2 motor

This page contains releases based on the merge of Leon fork(v0.20.0) and mspider65 fork(v7). 

## Release LCD3_v7
### Feature list
1. Better ADC conversion accuracy (CLK/3)
1. New Torque Sensor offset calibration procedure
1. New Cadence calculation algorithm (much faster detection start/stop
detection)
1. Four times faster ebike control loop (ebike_app_controller() called
every 25ms)
1. Fixed Battery ADC read bug in TIM1 IRQ.
1. Max IRQ duration from 630 CPU cycles (39us) to 452 CPU cycles (30us)
1. Max Field Weakening angle calculated based on motor speed
1. Higher Power Assist multiplier resolution (2% instead of 10%)

Binary files
[hex files](https://github.com/bbeschea/TSDZ2_wiki/blob/master/releases/ms.r7.beta1)