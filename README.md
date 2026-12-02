# Periodicity Detection in GPS Trajectories

Can daily and weekly routines be recovered automatically from raw location data? This project builds an **autocorrelation-based period detector from scratch**, compares it with **periodogram** (spectral) analysis, tests how well both survive realistic noise, and applies them to a real person's GPS logs from Microsoft's **GeoLife** dataset.

All the analysis is in [`gps_periodicity_analysis.ipynb`](gps_periodicity_analysis.ipynb), with outputs saved.

## Highlights

- **Synthetic benchmark:** a one-year trajectory sampled every 10 minutes (52,560 points), routed along real streets with OpenRouteService, with a weekday commute and a weekend supermarket trip.
- **Hand-written autocorrelation (ACF)** with a peak-multiple filter that recovers both cycles: daily (lag 144) and weekly (lag 1,008). The weekly cycle is the most prominent.
- **The periodogram** finds the same cycles (144 and ≈1,010) from the frequency side.
- **Robustness study:** with missing days and extra irregular trips injected, the ACF still picks out 1,008 as the dominant period at every noise rate.
- **Real-world analysis:** GeoLife participant 125 (96,522 GPS points). Transport-mode profiling, DBSCAN clustering of frequent places, activity-by-hour, and ACF and periodogram analysis on resampled movement distance reveal a 24-hour routine centred on Tsinghua University.

## 1. Synthetic trajectory

| Routine | Schedule | Period at 10-minute sampling |
|---|---|---|
| Home → Snellius (Leiden University) → home | Mon–Fri, leave 8:00, return 17:00 | 144 (daily) |
| Home → supermarket → home | Weekends | 1,008 (weekly) |

Latitude and longitude are combined into one signal, √(lat² + lon²).

![One simulated week of latitude](figures/synthetic_trajectory_week.png)

*One simulated week (latitude): five commuting days followed by weekend supermarket trips.*

## 2. Autocorrelation vs. periodogram

The ACF computes the correlation of the series with itself at every delay. Peaks that recur at whole multiples of themselves are counted. Here, 144 recurred 5 times and 1,008 recurred 26 times. The period with the highest autocorrelation is reported as the most prominent.

| ACF on the synthetic data | Periodogram on the synthetic data |
|---|---|
| ![Autocorrelation of the synthetic trajectory](figures/acf_synthetic.png) | ![Periodogram of the synthetic trajectory](figures/periodogram_synthetic.png) |

- **Autocorrelation:** finds peaks at daily (144) and weekly (1,008) lags. The weekly cycle is the most prominent because it repeats consistently all year.
- **Periodogram:** the strongest peak is the daily cycle (144), and the weekly cycle (≈1,010) is in the top 10. Some smaller hourly harmonics (72, 67, …) come from combining latitude and longitude non-linearly. On longitude alone, the daily and weekly cycles are the top two.
- **In short:** autocorrelation rewards *consistency* over time, while the periodogram rewards *frequency* in the signal.

## 3. Robustness to noise

| Noise source | How it's injected (scaled by `rate`) |
|---|---|
| Missing data | Drop part of one random day's records in `rate` random months |
| Irregular behaviour | Add an extra weekend trip to The Hague in `rate` random months |

| Missing days (rate = 5) | Extra weekend trips (rate = 3) |
|---|---|
| ![ACF with missing days](figures/acf_missing_days_rate5.png) | ![ACF with extra weekend trips](figures/acf_weekend_trips_rate3.png) |

- **Autocorrelation:** keeps detecting 144 and 1,008 under both noise types, and **1,008 stays the most prominent period** at every rate. At higher rates, extra peaks appear near the true cycles (e.g. 1,009 and 4,032).
- **Periodogram:** shows more small harmonics as noise grows, but its power stays concentrated on the daily and weekly cycles.

## 4. Real-world data: GeoLife participant 125

[GeoLife](https://www.microsoft.com/en-us/download/details.aspx?id=52367) is a public dataset of real GPS trajectories collected in Beijing by Microsoft Research Asia. Participant 125 has **96,522** logged points with transport-mode labels. About 35,000 points are unlabelled, and logging is irregular across days and months.

| Transport modes | Activity by hour of day |
|---|---|
| ![Transport mode frequency](figures/geolife_transport_modes.png) | ![Logs per hour of day](figures/geolife_hourly_activity.png) |

- **Transport modes:** walking and biking dominate. Bus, subway, car and train are used occasionally.
- **Activity:** logging peaks between 12:00 and 15:00, most of all around 14:00, so the periodicity analysis concentrates on that window.

**Frequent places (DBSCAN):** clustering trip start and end points finds one dominant cluster inside the **Tsinghua University** campus, with locations at most 1.8 km apart. Around 14:00 the participant repeatedly ends a bike ride at a playground near the student activity centre, which suggests the participant is a student.

![DBSCAN cluster sizes](figures/geolife_dbscan_clusters.png)

**Periodicity:** the logs are resampled to 1-minute intervals (forward fill for small gaps), and the ACF and periodogram are run on the minute-by-minute movement distance.

| ACF (1-minute resolution) | Periodogram (1-minute resolution) |
|---|---|
| ![Autocorrelation on GeoLife movement](figures/acf_geolife.png) | ![Periodogram on GeoLife movement](figures/periodogram_geolife.png) |

- **Autocorrelation:** recurring peaks at about 50 and 148 minutes into the active window (around 12:50 and 14:30).
- **Periodogram:** the strongest peak is at **1,439 minutes ≈ 24 hours**, confirming a daily routine.

### Interactive maps

The notebook builds Folium maps of the participant's movement. They're saved as HTML in [`maps/`](maps/) and can be opened in a browser:

- [All trips with start and end points](https://raw.githack.com/GoelPri25/gps-trajectory-periodicity-detection/main/maps/entire_start_end_map.html)
- [A single day, 10 May 2008: bike rides around campus](https://raw.githack.com/GoelPri25/gps-trajectory-periodicity-detection/main/maps/day_map.html)
- [Most frequently visited cluster](https://raw.githack.com/GoelPri25/gps-trajectory-periodicity-detection/main/maps/frequent_visit_map.html)

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export ORS_API_KEY=<your OpenRouteService key>   # only needed to regenerate the synthetic routes
jupyter notebook gps_periodicity_analysis.ipynb
```

For the real-world part, download GeoLife and place participant 125 at `data/geolife/125/` (`labels.txt` and `Trajectory/*.plt`).

## Tech

Python · NumPy · pandas · SciPy (periodogram, peak finding) · scikit-learn (DBSCAN) · geopy · Folium · OpenRouteService
