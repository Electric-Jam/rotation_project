# All of Us Fitbit Data

**Summary**: All of Us provides Fitbit wearable data for a subset of participants via the Researcher Workbench, covering heart rate, sleep, activity, and device metadata in seven BigQuery tables — raw from the Fitbit API with no AoU preprocessing.

**Sources**: raw/aou-fitbit-data-guide.md

**Last updated**: 2026-04-20

---

## Data Collection Mechanisms

Two pathways contribute Fitbit data (source: aou-fitbit-data-guide.md):

- **Bring Your Own Device (BYOD)**: participants self-consent via the AoU Participant Portal to share their existing Fitbit data
- **WEAR Study** (Wearables Enhancing All of Us Research): a sub-study that provided Fitbit devices to eligible participants

Data is sourced from two portals — **Vibrent** (PTSC) and **CareEvolution (CE)** — with minor differences in resolution and unit conventions (see below).

## Available BigQuery Tables

| Data type | Table | Granularity |
|---|---|---|
| Heart rate | `heart_rate_summary` | Daily summary by zone (out of range / fat burn / cardio / peak) |
| Heart rate | `heart_rate_minute_level` | 1-minute intervals (Vibrent) or 1-second intervals (CareEvolution) |
| Sleep | `sleep_daily_summary` | Daily totals (duration, efficiency, stage minutes) |
| Sleep | `sleep_level` | Per-epoch sleep stage (light / deep / REM / wake, or classic: asleep / restless / awake) |
| Activity | `activity_summary` | Daily totals (steps, floors, calories, active minutes) |
| Activity | `steps_intraday` | 1-minute step counts |
| Device | `device` | Device model, battery level, last sync time |

Note: `heart_rate_minute_level` will be renamed `heart_rate_intra_day` in a future release (source: aou-fitbit-data-guide.md).

## Data Quality: Adherence Bias

The most important data quality issue is **adherence bias** — devices are not always worn (charging, showering, forgetting). AoU provides no preprocessing; researchers must handle this directly (source: aou-fitbit-data-guide.md).

**Two standard preprocessing approaches:**

1. **Heart rate algorithm**: compute daily adherence = (minutes with HR data) / 1440. Apply a threshold to exclude days with insufficient wear.

2. **Step compliance definition**: define a valid day as ≥10 hours of wear time AND ≥100 steps reported. Reference: implemented in a prior AoU study (Nature Medicine 2022 wearables/phenome paper). Valid days are then selected for downstream analyses.

## Sleep Stage Details

Classic mode (older devices): `asleep`, `restless`, `awake`.
Stages mode (newer devices): `light`, `deep`, `REM`, `wake`.

When device is in classic mode, stages fields are null. The AoU pipeline expands both modes into separate fields. `minute_awake` comes from classic `awake`; `minute_wake` comes from stages `wake` (source: aou-fitbit-data-guide.md).

## Heart Rate Zones

Zones are defined as percentage of maximum heart rate = (220 − Age) (source: aou-fitbit-data-guide.md):

| Zone | % of max HR | Typical activity |
|---|---|---|
| Out of range | < 50% | Resting |
| Fat burn | 50–69% | Moderate (brisk walk) |
| Cardio | 70–84% | Vigorous (running) |
| Peak | > 85% | High-intensity interval |

## Activity Measurement Notes

- Elevation unit depends on source: Vibrent = feet; CareEvolution = meters
- 1 floor = 10 feet (3 metres) of ascent
- Calories in `activity_summary` include both active calories and basal metabolic rate (BMR)

## Relevance to Direction 4

Direction 4 of [[research-directions-beyond-clinical-notes]] proposes a wearable-anchored pre-diagnostic trajectory model for cancer. This Fitbit data confirms feasibility at the data level:

- **Heart rate variability** (derivable from minute-level HR) and **sleep stage disruption** are known early physiological signals in cancer trajectories
- **Activity decline** (steps/day, active minutes) may precede clinical diagnosis
- **Temporal depth**: WEAR Study and BYOD enrollment is ongoing; longitudinal coverage per participant may extend years before any cancer ICD code is assigned

Key open question: sample overlap between Fitbit participants and WGS participants. The [[aou-cdr-v8-data-dictionary]] lists wearables as available for a subset of participants but does not specify N. This overlap determines whether Direction 4 can be meaningfully combined with genomic data.

## Related pages

- [[aou-cdr-v8-data-dictionary]]
- [[all-of-us-genomics-2024]]
- [[research-directions-beyond-clinical-notes]]
- [[ehr-bias-confounding]]
