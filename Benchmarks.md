### Benchmarks

**Application code in use:** Simple sender/receiver test  
**Configuration:** Default configuration (with any tuning of the modules disabled)

Message sent interval [sec.] | Message count | Reception success rate
----------------------| ------------- | ----------------------
0.5 | 20000 | ~80%
0.125 | 20000 | ~99%
0.015 (all Serial.print's disabled) | 20000 | ~100%

***




