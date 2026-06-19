# Welcome to Waterpoint Documentation

This module implements the core logic for simulating the WaterPoint water 
balance model, designed for deployment within the [ranegland monitoring](https://rangelandmonitoring.eiar.gov.et/) platform. With some customization, this system builds upon the conceptual framework of the USGS waterpoint model, while relying exclusively on open‑source packages to support deployment within government institutions. In addition, model runtime has been optimized, enabling efficient handling of long‑term, multi‑year simulations in an open‑source environment.

### Key Features:
* **Geospatial Integration:** Utilizes Python's geospatial packages to perform 
    all necessary location-based and spatial calculations.

* **Scalability:** Leverages **Dask** for parallel processing across multiple 
    data points and time steps, significantly enhancing computational efficiency 
    and reducing simulation time.

* **Environment:** Easily deployable and reproducible. All required dependencies 
    can be installed using a standard Conda environment setup.
* **Operating System:** works fine on all operating systems.  


!!!note "Acknowledgements "
    This repository documentation is developed as part of the Livestock Water Monitoring and Risk Management System (LWMRMS) project, supported by the Gates Foundation (GF) and implemented by the Alliance of Bioversity International and the International Center for Tropical Agriculture (CIAT). The project is carried out in collaboration with the Ministry of Agriculture (MoA), the Ethiopian Institute of Agricultural Research (EIAR), the Oromia Agricultural Research Institute (OARI), the United States Geological Survey (USGS), and other key national and local institutions.



Contact us :fontawesome-solid-envelope-open-text: liyuneh.gebre@gmail.com
