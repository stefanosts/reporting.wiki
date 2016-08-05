In the present section, **Parametric CO2MPAS Gearbox Model** is described.

The model is divided into two "_sub-models_", for the two main transmission types: **manual** and **automatic**. The table bellow provides the main inputs used for each "_sub-model_", together with their source, while the outputs of the model are **gear_box_speeds_in**, **gear_box_powers_in**, and **gears** (for automatics).

| Parameter | Sub-model for Manuals | Sub-model for Automatics | Source / Comments |
| --------- | --------------------- | ------------------------ | ----------------- |
| gear_box_speeds_out | Required | Required | Calculated by the Final Drive Model |
| gear_box_powers_out | Required | Required | Calculated by the Final Drive Model |
| gear_box_ratios | Required | Required | Parametric Input |
| gears | Required | - | Parametric Calculated Input |
| MVL | - | Required |  Parametric Calculated Input |
| CMV | - | Required |  Parametric Calculated Input |
| eco_mode | - | Required | Default Input |