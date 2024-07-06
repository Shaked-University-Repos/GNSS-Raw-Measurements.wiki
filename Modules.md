# gnss_to_csv.py
- `parse_arguments`: Handles command-line arguments for specifying the input file and data directory using the argparse library.
- `read_data`: Reads GNSS measurements from a CSV file, distinguishing between 'Fix' and 'Raw' measurements.
- `preprocess_measurements`: Preprocesses GNSS measurements, including formatting satellite IDs, filtering GPS satellites, converting columns to numeric representations, generating timestamps, identifying epochs, and calculating additional parameters related to GNSS measurements.
- `calculate_satellite_position`: Calculates the position of each satellite in ECEF coordinates based on ephemeris data and transmit time.
- `main`: Initializes an EphemerisManager object, iterates over epochs in the measurements, calculates satellite positions, corrects measured pseudorange values, calculates Doppler shifts, and stores the processed data in a CSV file named "gnss_measurements_output.csv".

# rms_positioning.py
- `parse_arguments`: Parses command-line arguments for specifying the input CSV log file.
- `read_gnss_data`: Reads GNSS data from a CSV file using the pandas library.
- `positioning_function`: Computes the residuals between observed and estimated pseudoranges, weighted by signal strength (CN0) or inverse of Doppler shift.
- `solve_position_and_compute_rms`: Uses the least_squares optimization routine to estimate the receiver's position and compute the RMS error.
- `lla_from_ecef`: Converts ECEF coordinates to LLA using the navpy library.
- `process_satellite_data`: Processes GNSS data, grouping it by GPS time and computing the receiver's position and RMS error for each epoch.
- `main`: Parses command-line arguments, reads the GNSS data, processes it, and prints the results, including GPS time, estimated position (ECEF and LLA), and RMS error.

# gnss_processing.py
This module orchestrates the data processing flow between gnss_to_csv and rms_positioning modules. It first calls gnss_to_csv.py and then executes rms_positioning.py using the output from gnss_to_csv.py.

# live_gnss_processing.py
- `parse_arguments`: Parses command-line arguments for specifying the input device and output directory.
- `initialize_device`: Sets up the connection to the Android device using adb.
- `record_gnss_data`: Records live GNSS data from the connected Android device and stores it in a specified directory.
- `process_live_data`: Processes the recorded live GNSS data using gnss_to_csv and rms_positioning modules.
- `main`: Initializes the device, records live data, and processes it.

# gnss-data-viewer
A React-based web application for visualizing GNSS data.
- `App.js`: Main application file that handles view changes and renders components based on user interactions.
- `App.css`: Styling for the web application.

# components Directory:
- `CSVReader.js`: Fetches GNSS data, parses the CSV file, and displays it in a table with filtering options for different constellations.
- `LogFileSelector.js`: Provides an interface for selecting log files for processing.
- `SatelliteView.js`: Visualizes satellite positions.
- `KmlViewerComponent.js`: Renders KML files for geographic visualization.

# gnssutils Directory
- `android_adb_utils.py`: Utility functions for interacting with Android devices using adb.
- `constants.py`: Defines constants used across multiple modules.
- `ephemeris_manager.py`: Manages ephemeris data for satellite position calculations.

# Data Directory:
This directory contains GNSS log files categorized into good recordings and spoof recordings.

- Good Recordings:
 - gnss_log_2024_04_13_19_51_17.txt
 - gnss_log_2024_04_13_19_52_00.txt
 - gnss_log_2024_04_13_19_53_33.txt
- Spoof Recordings:
 - Beirut.txt
 - Beirut2.txt
 - Cairo.txt

# Android Platform Tools Directory:
This directory contains tools for connecting Android devices to a PC to record live GNSS data.