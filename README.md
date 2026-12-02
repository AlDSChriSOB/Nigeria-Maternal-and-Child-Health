# Nigeria maternal and child healthcare gaps

**Decision:** Which state groups warrant closer review of delivery and child vaccination coverage?

[2024 Nigeria DHS final report](https://www.dhsprogram.com/pubs/pdf/FR395/FR395.pdf), tables 9.8 and 10.4. The release has 90 national, state/FCT, residence and wealth-group estimates. Nationally, 43.3% of live births were delivered in a facility and 39.4% of children aged 12–23 months were fully vaccinated with basic antigens. Compare both published wealth gaps and residence gaps in the dashboard. These are descriptive indicators, not clinical outcomes, controlled estimates, or measured LGA results; do not treat state estimates as causal or statistically distinguishable. The output retains source cautions for limited cells and weighted denominators.

Run `python run.py --test` for an offline rebuild and verification. `python run.py --refresh --test` re-extracts the public provider PDF, requiring Poppler's pdftotext. View `index.html`, use the filter, and download observations.csv. See provenance.json for the source SHA256. No microdata or original PDF is bundled.
