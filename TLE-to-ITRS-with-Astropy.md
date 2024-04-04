```python
from sgp4.api import Satrec
from sgp4.api import SGP4_ERRORS

# Satellite TLE
tle_line1 = '1 25544U 98067A   19343.69339541  .00001764  00000-0  38792-4 0  9991'
tle_line2 = '2 25544  51.6439 211.2001 0007417  17.6667  85.6398 15.50103472202482'

satellite = Satrec.twoline2rv(tle_line1, tle_line2)

# set time of observation eq to satellite epoch
from astropy.time import Time
t = Time(satellite.jdsatepoch + satellite.jdsatepochF, format='jd')

# propagate satellite pos to julian date t (in face no propagation is done as t eq TLE epoch)
error_code, teme_p, teme_v = satellite.sgp4(t.jd1, t.jd2)
if error_code != 0:
    raise RuntimeError(SGP4_ERRORS[error_code])

from astropy.coordinates import TEME, ITRS, CartesianDifferential, CartesianRepresentation
from astropy import units as u

teme_p = CartesianRepresentation(teme_p*u.km)
teme_v = CartesianDifferential(teme_v*u.km/u.s)
teme = TEME(teme_p.with_differentials(teme_v), obstime=t)
itrs = teme.transform_to(ITRS(obstime=t))

print('TEME R:', teme_p, '\nTEME V:', teme_v, '\nunixtime:', t.unix, '\ndUT1:', t.delta_ut1_utc, '\nITRS R:', itrs.earth_location, '\nITRS V:', itrs.velocity)
```