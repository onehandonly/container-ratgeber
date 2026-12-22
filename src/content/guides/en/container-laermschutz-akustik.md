---
title: "Noise Control and Acoustics in a Container: Drumming, Echo and Neighbours"
description: "Why containers are noisy, which sound paths exist and which measures work: worked examples on weak points, reverberation, distance and lost space, rain noise, impact sound and limit values for neighbours (German rules)."
lang: "en"
category: "Living"
icon: "wohn"
readingTime: 12
published: 2026-09-30
updated: 2026-12-22
lead: "A steel container drums in the rain, echoes when you talk and carries footsteps. Where the sound really comes from – and which measures bring it under control."
order: 75
draft: false
---

Anyone who stands in an unconverted container for the first time and claps their hands hears it immediately: a short, hard echo that keeps ringing for a moment. In rain, the drumming on the roof is added. In a storage container this does not matter. In a home office, a guest room or a living space it is a real quality issue – and it cannot be solved with a single sheet of insulation, because several different problems are hiding behind it.

This guide separates those problems, works through two typical situations with numbers and shows which measure suits which problem. How insulation is built up in general is covered in [Insulating a container](/en/ratgeber/container-daemmen); here we deal with sound only. Legal references relate to **German law**.

## Four different sound problems

"The container is noisy" usually means one of these four phenomena. They have different causes and need different remedies.

| Problem | What happens | Typical symptom | Effective direction |
| --- | --- | --- | --- |
| **Airborne sound from outside** | Traffic, voices and machinery pass through walls, windows, doors and gaps | You can follow conversations outside | Mass, airtightness, good windows and doors |
| **Impact noise from weather (rain, hail, branches)** | Drops set the thin sheet vibrating, and the sheet radiates the sound inwards | Drumming and hissing in rain | Damping the sheet, mineral insulation in the roof build-up |
| **Structure-borne and footfall sound** | Footsteps, moving furniture or building services excite the frame, and sound travels through the structure | Thumping in the neighbouring module, vibrating floor | Decoupling (floating floor, resilient bearings) |
| **Room acoustics (reverberation)** | Hard, smooth surfaces reflect sound for a long time | Echo, poor speech intelligibility, "bathroom sound" | Sound absorbers: panels, carpet, curtains, furniture |

The key distinction is between **sound insulation** (stopping sound from getting through) and **sound absorption** (soaking sound up inside the room). A heavy wall insulates but absorbs nothing; an acoustic panel absorbs but hardly insulates. Many disappointments come from ordering one and expecting the other.

## Why the container is a special case acoustically

Three properties set the container apart:

- **Little mass per area.** The side walls are made of steel sheet typically about 1.5 to 2 mm thick. One square metre of 1.6 mm steel weighs roughly 12.6 kg (7,850 kg/m³ × 0.0016 m); at 2 mm it is about 15.7 kg. A solid masonry wall weighs many times more. According to the mass law, the rule of thumb is that doubling the mass per unit area improves sound insulation by a few decibels – ideally about 6 dB. Thin sheet steel therefore starts from a low level.
- **A stiff, continuous steel body.** Steel conducts vibration very well and damps it hardly at all. Whatever is introduced into the frame spreads across walls, floor and roof (flanking transmission).
- **Large, smooth, hard surfaces.** Paint on steel reflects almost everything, inside and out. The corrugated profile scatters sound slightly but does not replace absorbers.

The sheet is thus at once a **poor insulator** and a **good loudspeaker**: it lets outside noise through more easily than a masonry wall, and it radiates excited vibrations into the room like a membrane.

## Worked example 1: the weakest component decides

A common misconception is: "If the wall is well insulated, it will be quiet." In fact, what counts is the **total area including all weak points**. The resulting sound reduction index of a composite wall is calculated from the area shares Si and the sound reduction indices Ri of its parts (energy sum):

R_res = −10 · log10 ( Σ (Si / S_total) · 10^(−Ri/10) )

**Assumption (purely illustrative, not manufacturer data):** A long wall measures about 5.90 m × 2.39 m ≈ 14.1 m². The insulated wall build-up achieves 40 dB. A window of 1.2 m² is installed.

| Variant | Calculation (simplified) | Result, whole wall |
| --- | --- | --- |
| Wall without openings | just 40 dB | 40 dB |
| Window rated 30 dB | 12.9 m² at 40 dB + 1.2 m² at 30 dB | approx. 37.5 dB |
| Window rated only 25 dB | 12.9 m² at 40 dB + 1.2 m² at 25 dB | approx. 34.4 dB |
| Wall improved to 45 dB, window 30 dB | 12.9 m² at 45 dB + 1.2 m² at 30 dB | approx. 39.4 dB |

The result: the window (only about 8.5 % of the wall area) costs 2.5 to 5.6 dB in this example. And improving the wall from 40 to 45 dB brings only about 2 dB overall as long as the window stays the same. Only a better window lifts the total noticeably again.

**Leaks matter even more.** If just 1 % of the area stays open (gaps, cable penetrations, ventilation slots, a badly closing door), that limits the overall insulation to roughly 20 dB – no matter how good the rest of the wall is (−10 · log10 0.01 = 20). This is why airtight detailing of connections matters at least as much as the thickness of insulation in acoustically demanding containers. If you cut in windows and doors, seal the joints with permanently elastic sealant; details on the openings are in [Retrofitting windows and doors](/en/ratgeber/container-fenster-tueren-nachruesten).

Airtight does not mean without fresh air, however: the better the joints are sealed, the more you depend on planned ventilation, for instance through sound-attenuated air inlets and outlets. A permanently tilted window largely cancels out the effort put into sound insulation. Basics in [Ventilating a container](/en/ratgeber/container-belueftung).

## Worked example 2: reverberation in a 20 ft container

Reverberation time describes how long a sound keeps ringing in a room. A rough estimate uses Sabine's formula:

T = 0.163 · V / A

Here V is the room volume in m³ and A the equivalent absorption area in m² (area × mean absorption coefficient α). For small, elongated rooms the formula is only an approximation, but it is good enough to compare variants.

**Calculation with the internal dimensions of a 20 ft container** (approx. 5.90 × 2.35 × 2.39 m, see [Container sizes and dimensions](/en/ratgeber/container-groessen-und-masse)):

- Volume: approx. 33.1 m³
- Total room surface (walls, floor, ceiling): approx. 67.2 m²

| Fit-out (assumed mean absorption coefficient α) | Absorption area A | Reverberation time T |
| --- | --- | --- |
| Empty raw container, everything hard (α ≈ 0.05) | approx. 3.4 m² | approx. 1.6 s |
| Fitted out with wall lining and furniture (α ≈ 0.10) | approx. 6.7 m² | approx. 0.8 s |
| Plus acoustic ceiling, carpet, curtains (α ≈ 0.20) | approx. 13.4 m² | approx. 0.4 s |

The α values are assumptions for illustration, not measurements. They do show the order of magnitude: an empty container rings about four times as long as a sensibly furnished one. For speech in small rooms, reverberation times of around half a second are commonly perceived as pleasant. You will not reach that target in a container with insulation alone, but with **absorbers**: an acoustic ceiling, carpet or carpet tiles, curtains, a full bookshelf, upholstered furniture.

A side effect: a container is narrow (approx. 2.35 m). Between the parallel long walls, so-called flutter echoes arise easily. Absorbers on one of the two long walls, or irregular surfaces (shelves, pictures, curtains), help against this.

## Measures by problem: a decision table

Before spending money, identify the dominant problem. The table below sorts measures; costs are deliberately not stated generically, because they depend heavily on execution and region.

| Your main problem | Sensible | Less sensible |
| --- | --- | --- |
| Rain on the roof is too loud | Mineral wool in the roof build-up, anti-drumming coating or damping mats on the inside of the sheet, suspended ceiling | Thin foam sheeting alone, purely decorative cladding |
| Road or machinery noise gets in | Heavy boarding (e.g. two layers of plasterboard or gypsum fibreboard), mineral wool, windows and door with good sound insulation, tight connections | Paint or wallpaper only |
| Echo during calls and conversations | Acoustic ceiling, wall absorbers, carpet, curtains | Additional wall insulation (barely changes the echo) |
| Footsteps and thumping in the next module | Floating floor with impact sound insulation, resilient layers between modules | Thin floor coverings without decoupling |
| Building services hum (fans, heat pump, fridge) | Resilient mounting, distance from the wall, quiet appliances, silencers | Insulating the walls only |

Two practical notes:

- **Two layers beat one thick one.** For drywall partitions, double boarding with staggered joints is usually more effective than a single board of the same total thickness, because the joints of the first layer are covered by the second.
- **Mineral wool rather than rigid foam when sound matters.** Open, fibrous insulation damps the air vibrations in the cavity. Stiff rigid foam boards do not. For thermal insulation, rigid foam may still have its place; the thermal-bridge issue is covered in [Thermal bridges in containers](/en/ratgeber/waermebruecken-container).

## What acoustic measures cost in space

Extra boarding and mineral wool come out of an already tight interior. **Assumption:** the wall build-up adds 8 cm on all four sides.

| Condition | Internal dimensions approx. | Floor area approx. |
| --- | --- | --- |
| Raw | 5.90 × 2.35 m | 13.9 m² |
| With 8 cm build-up all round | 5.74 × 2.19 m | 12.6 m² |

That is about 1.3 m² less. In height, a suspended ceiling and floating floor add up too: with an assumed 10 cm of ceiling and 8 cm of floor build-up, a standard container of 2.39 m is left with only about 2.21 m, a high cube of 2.70 m with about 2.52 m. If you want to use the room permanently and care about sound, consider a [high cube](/en/container/high-cube-container) from the start and check the clear room height required for your use.

## Rain noise in detail

Rain is the classic, because the roof is the largest and most strongly excited surface. The sheet vibrates and the interior is the back of the membrane. What helps, in order of effectiveness:

1. **A decoupled suspended ceiling** below the roof, with mineral wool in the cavity. The ceiling is not directly connected to the vibrating sheet.
2. **Damping the sheet itself**, for example with bonded damping mats or a well-adhering heavy coating. This reduces the "drumming" but does not replace an insulating layer.
3. **A roof build-up on the outside** (such as a second roof or a green roof): it takes the impact of the drops directly. This is more complex, and needs checking for building law and structural reasons; for roof loads, [Photovoltaics on a container](/en/ratgeber/photovoltaik-auf-dem-container) is also relevant.

A note on moisture: any insulation on the inside of the sheet moves the dew point. Without a proper vapour barrier and ventilation concept, condensation can form between sheet and insulation. Read [Ventilating a container](/en/ratgeber/container-belueftung) before you close up roof or walls.

## Footfall and structure-borne sound with coupled modules

Where several containers stand side by side or on top of each other, structure-borne sound becomes an issue. Steel on steel transmits vibration almost unchecked. Common starting points:

- **Floating floor:** an impact sound insulation layer goes on the timber floor, topped by a dry screed or board layer that has no rigid connection to the walls. A perimeter edge strip is important.
- **Resilient layers** in the contact areas of coupled or stacked containers. Whether and how this is possible depends on the structural design and the type of connection; clarify it with a structural engineer before you interfere with the load path. Basics on connections are in [Stacking and coupling containers](/en/ratgeber/container-stapeln-und-koppeln).
- **Partition as a separate stud wall** with mineral wool, rather than sandwich panels directly on the steel.

For residential use with third parties in the neighbouring module (for example letting), the sound insulation requirements of building law also come into play. In Germany, DIN 4109 is the usual reference standard for dwelling separating walls; which values are binding in a given case is clarified in planning with the building authority or a specialist planner.

## Outwards: noise for the neighbours

Acoustics is not only about the interior. If you make music, run a workshop or operate machinery in the container, noise is emitted outwards. Then emission-control rules apply.

The immission limit values of Germany's TA Lärm serve as an orientation (it applies to noise from installations, and is often used as a yardstick for heat pumps and air conditioners too). The values are assessed in front of the nearest window of a noise-sensitive room:

| Type of area | day (6 am – 10 pm) | night (10 pm – 6 am) |
| --- | --- | --- |
| Purely residential area | 50 dB(A) | 35 dB(A) |
| General residential area | 55 dB(A) | 40 dB(A) |
| Core, village and mixed-use area | 60 dB(A) | 45 dB(A) |
| Urban area (urbanes Gebiet) | 63 dB(A) | 45 dB(A) |
| Commercial area | 65 dB(A) | 50 dB(A) |

At night, the loudest full hour is what counts. In purely and general residential areas (as well as spa areas and at hospitals), a surcharge of 6 dB also applies during particularly sensitive times, on working days roughly from 6 to 7 am and from 8 to 10 pm, and at certain times on Sundays and public holidays.

For context: a level difference of 10 dB is perceived roughly as a doubling or halving of loudness, and +3 dB means twice the sound power. A device running at night that reaches 40 dB(A) at the neighbour's window in a general residential area is exactly at the limit; doubling the source (+3 dB) exceeds it.

### Worked example 3: how much distance does an outdoor unit need?

**Assumption:** an outdoor unit, for instance of an air conditioner on an office container, produces a sound pressure level of 55 dB(A) at 1 m. In open terrain, the level from a small source falls by approximately 6 dB each time the distance doubles: Lp(r) = Lp(1 m) − 20 · log10 r.

| Distance to the neighbour's window | One unit | Two identical units (+3 dB) |
| --- | --- | --- |
| 2 m | approx. 49 dB(A) | approx. 52 dB(A) |
| 4 m | approx. 43 dB(A) | approx. 46 dB(A) |
| 8 m | approx. 37 dB(A) | approx. 40 dB(A) |

To meet 40 dB(A) at night in a general residential area on paper, one unit needs about 5.6 m of distance and two units about 7.9 m. This is only a first estimate: reflections from walls (including the container wall itself), tonal noise and other installations already present can worsen the result.

**Watch the data sheet:** manufacturers often state the **sound power level**, not the sound pressure level at a given distance. Both are in decibels but are not comparable. For a source on hard ground, the sound pressure level at 1 m is approximately 8 dB below the sound power level.

Important: for leisure and hobby noise, music or lawn mowing, other rules partly apply (state emission-control laws, municipal by-laws, quiet hours). You will find the zoning of your plot in the development plan; for distances and neighbour issues see [Neighbour law and boundary distances](/en/ratgeber/container-nachbarrecht-grenzabstand).

## An order of work that has proved its worth

1. **Define the goal:** what should become quieter – the room inside, the container towards the outside, or both?
2. **Find the biggest weak point:** door, window, gaps, roof. A test: at dusk, put a bright lamp inside and look outside for light escaping at joints – where light passes, sound passes.
3. **Airtightness before mass:** close gaps and penetrations first, then add mass.
4. **Do not forget roof and floor** if rain or footfall noise is the issue.
5. **Absorbers last**, but do not skip them: without them the room stays echoey.
6. **Have it measured for sensitive uses** (recording studio, letting, bedroom in a noisy area): specialist planners can calculate components and carry out acceptance measurements.

## Important note

This guide gives orientation and does not replace acoustic design or legal and building advice. The worked examples use assumed values and simplified formulas; real components deviate. The binding requirements derive from the state building codes, the technical building rules in force, TA Lärm or the state emission-control laws, and local rules. Whether a permit is needed for the fit-out or a change of use depends on location, duration and use – see [Building permit for containers](/en/ratgeber/container-baugenehmigung).

## In short

A container is not acoustically a "bad building" but a light one: little mass, lots of hard surface, continuous steel. If you keep the four sound problems apart, you save money – echo needs absorbers, rain noise needs roof measures, outside noise needs airtightness and mass, footfall needs decoupling. And because the weakest component decides the result, look at windows, door and joints before investing in wall insulation. How to approach the fit-out as a whole is described in [Converting a container into living space](/en/ratgeber/wohncontainer-ausbauen).
