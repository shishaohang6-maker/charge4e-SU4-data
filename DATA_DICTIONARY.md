# Data dictionary

All tables are whitespace-delimited. Lines beginning with `#` are comments.
Uncertainties are statistical error estimates.

## Zero-temperature data

### `Data_by_J/.../pair2e_R`

| Column | Quantity |
| --- | --- |
| 1 | Linear system size `L` |
| 2 | Interaction strength `J` |
| 3 | Charge-2e correlation ratio |
| 4 | Statistical uncertainty |

### `Data_by_J/.../pairne_R`

| Column | Quantity |
| --- | --- |
| 1 | Linear system size `L` |
| 2 | Interaction strength `J` |
| 3 | Charge-4e correlation ratio |
| 4 | Statistical uncertainty |

### `Data_by_J/.../superfluid`

| Column | Quantity |
| --- | --- |
| 1 | Interaction strength `J` |
| 2 | Superfluid stiffness |
| 3 | Statistical uncertainty |

### `Data_by_L/.../pair2e_sf`

| Column | Quantity |
| --- | --- |
| 1 | Linear system size `L` |
| 2 | Interaction strength `J` |
| 3 | Charge-2e structure factor |
| 4 | Statistical uncertainty |

### `Data_by_L/.../pairne_sf`

| Column | Quantity |
| --- | --- |
| 1 | Linear system size `L` |
| 2 | Interaction strength `J` |
| 3 | Charge-4e structure factor |
| 4 | Statistical uncertainty |

## Finite-temperature data

### `stiffness/.../SF_stiffness`

| Column | Quantity |
| --- | --- |
| 1 | Linear system size `L` |
| 2 | Temperature `T` |
| 3 | Superfluid stiffness |
| 4 | Statistical uncertainty |

### `SAC_spectrum/.../Aom_1`

| Column | Quantity |
| --- | --- |
| 1 | Frequency `omega` |
| 2 | Spectral function `A(omega)` |

The first line of each spectrum file contains the header `# omega A_avg`.

