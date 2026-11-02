# geoskill-coastal-flood-risk

> Coastal flood risk assessment using static bathtub inundation with ocean connectivity. Simulates sea level rise and storm surge scenarios, assesses population/building/infrastructure exposure, and identifies adaptation priority zones.

See [SKILL.md](SKILL.md) for full usage, inputs and outputs.

## Quick start

```bash
# Synthetic demo mode (no input files needed)
python scripts/coastal_flood_risk.py --output-dir ./cfr-output

# With custom water levels
python scripts/coastal_flood_risk.py --water-levels "0.5,1.0,2.0" --output-dir ./cfr-output

# With coastal defenses
python scripts/coastal_flood_risk.py --defense-height 2.0 --output-dir ./cfr-output

# Without ocean connectivity (pure bathtub)
python scripts/coastal_flood_risk.py --connectivity false --output-dir ./cfr-output
```

## License

MIT
