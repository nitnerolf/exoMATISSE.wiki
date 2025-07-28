# Tutorial

## Step 1: Organize Observation Data

Put your raw MATISSE files in a dedicated folder such as:

```
data/2025-03-01_HD72946/
```

## Step 2: Create Configuration

Minimal config file (`config.yaml`):

```yaml
input_dir: data/2025-03-01_HD72946/
output_dir: results/HD72946/
co2_file: OPTRA/n_co2/nco2.json
use_balance_correction: true
```

## Step 3: Run the Pipeline

```bash
python OPTRA/op_pipeline.py --config config.yaml
```

## Step 4: Visualize Results

```bash
python OPTRA/op_vis.py results/HD72946
```

## Step 5: Optimize Phase Correction (Optional)

```bash
python OPTRA/phase_correction/minimize_ab_method.py
```