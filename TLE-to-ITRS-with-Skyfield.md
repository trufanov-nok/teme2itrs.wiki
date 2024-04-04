```python
import numpy as np
from skyfield.api import EarthSatellite, wgs84, load
from skyfield.framelib import itrs

ts = load.timescale()

line1 = '1 25544U 98067A   19343.69339541  .00001764  00000-0  38792-4 0  9991'
line2 = '2 25544  51.6439 211.2001 0007417  17.6667  85.6398 15.50103472202482'

satellite = EarthSatellite(line1, line2, '', ts)
geocentric = satellite.at(satellite1.epoch)
pos, vel = geocentric.frame_xyz_and_velocity(itrs)
print('unixtime:', satellite.epoch.to_astropy().unix, '\ndUT1:', satellite.epoch.dut1 ,'\nITRS R:', pos.km, '\nITRS V:', vel.km_per_s)
```