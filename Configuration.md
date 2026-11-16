Everything is in `config/immaterialstorage_sd-common.toml`. Upgrade multipliers stay in **Storage Drawers' own config**, so one setting sizes every drawer alike.

| Option | Default | What it does |
|---|---|---|
| `energyDrawerBaseCapacity` | `500000` | FE of an unupgraded Energy Drawer. |
| `fluidDrawerBaseCapacity` | `32000` | mB of an unupgraded Fluid Drawer, shared by its compartments. |
| `chemicalDrawerBaseCapacity` | `32000` | mB of an unupgraded Chemical Drawer (Mekanism). |
| `sourceDrawerBaseCapacity` | `32000` | Source of an unupgraded Source Drawer (Ars Nouveau). |

A new value applies to a drawer the next time it loads or changes upgrades. **Lowering it never destroys anything:** a drawer holding more than its new size keeps it all.
