# Distillation sequence

A mixture of methane, benzene, toluene and biphenyl can be separated in two columns, and the order of the separations can be chosen. This project designs both options and compares them.

*Individual university project. Tools: Aspen HYSYS, Aspen Plus.*

- **Option 1:** separate methane and benzene first, then split toluene from biphenyl.
- **Option 2:** remove biphenyl first, then split methane and benzene from toluene.

## Approach

- Estimated the size of each column with a shortcut method.
- Built detailed column models in Aspen Plus and set them to meet the required product recoveries.
- Optimized the feed position in each column to reduce energy use.
- Compared a taller design that uses less energy with a more compact one that uses more.
- Modeled the two options again in Aspen HYSYS, at steady state.

## Results

These numbers come from the Aspen Plus models.

| | Design | Total stages | Heating | Cooling |
|---|---|---|---|---|
| Option 1 | Taller | 146 | 278 kW | 238 kW |
| Option 1 | Compact, optimized feed | 87 | 374 kW | 334 kW |
| Option 2 | Taller | 201 | 388 kW | 347 kW |
| Option 2 | Compact, optimized feed | 86 | 512 kW | 471 kW |

- **Option 1 is better.** With almost the same number of stages, the compact design needs about 27% less heating than Option 2.
- **Fewer stages cost energy.** The compact version of Option 1 saves 59 stages but needs about 96 kW more heating.
- **Both options share a weakness.** The biphenyl product leaves at about 490 °C at the given pressure, which would be difficult in a real plant.

## Files

- [Aspen HYSYS model](distillation_steady_state.hsc) (steady state, opens in Aspen HYSYS)
