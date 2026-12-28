This is the official repository for the paper: [L-MTSF: large-scale datasets for re-evaluating long-term multivariate time series forecasting](https://www.nature.com/articles/s44387-026-00146-7.pdf). The full dataset and code will be made available soon.

For datasets split into multiple archive parts (`.zip.001`, `.zip.002`, etc.), ensure all parts are placed in the same directory and run the following command to extract them:

```bash
7z x <dataset_name>.zip.001
```

> **Note:** Replace `<dataset_name>` with the actual dataset name (e.g., `Traffic-L`). These archives were compressed using `7z a -tzip -v90m <dataset_name>.zip <dataset_name>.csv`.

-   **Weather-L**: Extension of the Weather benchmark dataset; 21 different kinds of weather measurements from the WS Beutenberg station
at [Weather Station Data](https://www.bgc-jena.mpg.de/wetter/) (CC-BY-4.0).
-   **Traffic-L**: Extension of the Traffic benchmark dataset; Road occupancy rates from 862 stations in District 4 (Bay Area) from [California’s Performance Measurement System (PeMS)](https://pems.dot.ca.gov). 