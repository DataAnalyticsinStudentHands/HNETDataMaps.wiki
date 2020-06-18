### Import

The system reads the incoming files as they arrive and uses the incoming data folder as indicator for the site (e.g. incoming/UHCBH_DAQFactory will result in data points for site 482010570 (UH Clear Broke Highschool).

The incoming file names have to have the correct site name in it matching the site name in the folder, e.g.
a file in incoming/UHCBH_DAQFactory should be named HNET_CBH_TCEQ_[date].txt

The 10s data files that are stored in the incoming folder need a header. We are using the header information to store the data under a schema. We expect columns for flags and measurements(channels). The format for the header is as follows:

HNET\_[site]\_[instrument]\_Flag for Flag columns

HNET\_[site]\_[instrument]\_[channel]\_[unit] for measurement columns

The actual information extracted from the header are:
* instrument
* channel

The rest of the header is not directly used but *must* exists. The data will be stored under the instrument (each instrument will have a flag that is applied to all channels). 





We will use the flags as reported in the 10s data files. 

In addition, the system checks certain measurements and flags them with a 9(N):
a) Wind Speed > 35 m/s (flags both WS and WD)
b) NOx < -1 ppbv
c) O3 > 250 ppbv

Those data points will not be taken into account for 5 min average calculations.
### Flag and data calculation for 5 minute aggregated data

The datapoint will be calculated as the average of the available data points for the whole period.

Only if 75% of all data points in the period the data point will be flagged with a "K"(valid).

If there are not enough valid data points, the algorithm checks the flags of the 10 second data for the whole period and finds out which flag is the majority. The calculated data point will be flagged according to the majority.

The following Table shows all flag values that the system can deal with (anything else might cause problems)

| Flag Value | Flag Description | Flag Label | Color 5min Data |
|------------|------------------|------------|-----------------|
| 0          | zero             | Q          | orange           |
| 1          | valid            | K          | red (#BF0B23)   |
| 2          | span             | Q          | orange          |
| 3          | span             | Q          | orange          |
| 4          | span             | Q          | orange          |
| 5          | span             | Q          | orange          |
| 8          | maintenance      | P          | grey            |
| 9          | offline          | N          | black           |

