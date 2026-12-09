# jyas-ephemeris

Build serious Jyotisha software and you eventually hit the same tollbooth: the Swiss Ephemeris,
under AGPL or a paid licence. jyas-ephemeris is the way around it. It is an Apache-2.0 ephemeris
core written from published astronomy (VSOP87D, ELP-2000/82, IAU nutation, Meeus) in pure
standard-library Python, with zero runtime dependencies, and it has been in production since August
2026.

```python
from jyas_ephemeris import (julian_day, julian_ephemeris_day, apparent_longitude_deg,
                            sidereal_longitude_deg, nakshatra_info, tithi_info)

jd = julian_day(2026, 1, 14, 6.5)          # 14 Jan 2026, 06:30 UT
jde = julian_ephemeris_day(jd)             # Terrestrial Time, via Delta T

sun = apparent_longitude_deg("sun", jd)    # tropical, apparent, of date
print(f"Sun   {sun:.4f}°  sidereal (Lahiri) {sidereal_longitude_deg(sun, 'lahiri', jde):.4f}°")
print("Nakshatra", nakshatra_info(jd))
print("Tithi    ", tithi_info(jd))
```

```text
Sun   294.0901°  sidereal (Lahiri) 269.8694°
Nakshatra {'index': 17, 'name': 'Anuradha', 'lord': 'Saturn', 'end_jd_ut': 2461055.398368477}
Tithi     {'index': 26, 'name': 'Ekadashi', 'paksha': 'Krishna', 'end_jd_ut': 2461055.0161043573}
```

## How accurate

Measured on 2026-08-27 against NASA/JPL DE440s, apparent longitude of date, over 1900–2100:

| Body | Worst error |
|---|---|
| Sun, Venus | 0.46″ |
| Mercury | 0.50″ |
| Mars | 0.59″ |
| Saturn | 0.77″ |
| Jupiter | 1.07″ |
| Moon (abridged ELP-2000/82) | 10.67″ |

A nakshatra pada is 200″ wide. Ayanamsa, houses, rise/set and tithi residuals, and where each one
comes from, are in [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md). The optional DE440s kernel
(`tools/fetch-kernels.py`) is today the validation reference, found and fetched by the library
but not yet a position source.

## Why independent matters

The licence boundary is mechanical, not aspirational. This repository does not include, link,
vendor or depend on Swiss Ephemeris code or data, and CI runs `tools/check-privacy.sh`, which
rejects its files, imports and data (alongside personal-data shapes) before they can land. Every
function names the algorithm it implements and is checked against printed reference values with
explicit tolerances; invented references are not validation. If you want an encumbered engine,
integrate it in your own project behind your own adapter, not here.

The Python core is the reference implementation. A Rust core comes next, held to the same
behaviour by frozen golden vectors ([docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)).

## What's shipped (0.1–0.4)

| Area | Status |
|---|---|
| Calendar / Julian-day primitives, Delta T | **0.1.0** |
| Sidereal time, obliquity, nutation | **0.1.0** |
| Sun + Mercury–Saturn apparent positions (VSOP87D) | **0.1.0** |
| Moon + lunar nodes (Meeus abridged ELP-2000/82) | **0.2.0** |
| Ayanamsa conversions (7 systems, Lahiri default) | **0.3.0** |
| Placidus (+equal/whole-sign) houses | **0.4.0** |
| Sunrise/sunset (+transit) | **0.4.0** |
| Panchanga boundaries + Vimshottari reference layout | **0.4.0** |
| Golden vectors (Rust acceptance contract) | **0.4.0** |
| MCP stdio server (prototype) | **0.4.0** |
| Optional JPL kernel tier (DE440s fetch + discovery) | **0.1.0** (discovery + fetch helper) |
| Dasha period engine above the astronomy layer | consumer-side (jyas) |

## Start using it

From source (no PyPI package yet):

```sh
python3 -m pip install .
```

Each module documents its algorithm in its docstrings; a usage guide is still to be written.

## Development

The Python prototype lives under `python/`; it is the reference
implementation whose behaviour the future Rust core must reproduce
(`docs/ARCHITECTURE.md`).

```sh
cd python
python3 -m pip install -e . pytest
python3 -m pytest tests/ -q
../tools/check-privacy.sh     # run before every commit
```

Optional JPL kernel for the validation tier:

```sh
tools/fetch-kernels.py        # DE440s into the cache dir, md5-verified
```

## License

Code is [Apache-2.0](LICENSE); documentation is [CC BY-SA 4.0](LICENSE-CC-BY-SA-4.0). Read
[CONTRIBUTING.md](CONTRIBUTING.md) before sending a change. JYAS is a trademark, not licensed by
either; see [TRADEMARKS.md](TRADEMARKS.md).
