The SoundHub ecosystem relies on several specialized tools that handle different aspects of audio processing, configuration management, and API development. These tools are designed to work together but can also be used independently in other projects.

## Table of Contents

- [Audio Processing](#audio-processing)
  - [Soundhub Utils](#soundhub-utils)
  - [Sox Tensorflow](#sox-tensorflow)
- [Python Infrastructure](#python-infrastructure)
  - [API Dock](#api-dock)
  - [Cocina](#cocina)

---

## Audio Processing

### Soundhub Utils ( https://github.com/SchmidtDSE/soundhub_utils )

[Soundhub Model Runner](https://github.com/SchmidtDSE/soundhub_model_runner) uses `soundhub_utils` all audio I/O operations, downloading recordings from the SoundHub API's S3 storage and generating spectrograms for model inference.

**Key Capabilities**:
- [Multi-platform I/O](https://github.com/SchmidtDSE/soundhub_utils/blob/main/soundhub_utils/io/io.py): Read audio files from S3, Google Cloud Storage, HTTPS URLs, and local filesystems through a unified interface. Importantly this includes **Partial FLAC support to allow for time-range audio extraction without downloading entire files
- [Spectrogram Generation](https://github.com/SchmidtDSE/soundhub_utils/blob/main/soundhub_utils/audio/audio.py): Offers multiple different approaches to spectrogram generation.  This includes "Sox-style" spectrograms needed for the PNW-OWL model (see [below](#sox-tensorflow)).

### Sox Tensorflow

**GitHub**: https://github.com/SchmidtDSE/sox_tensorflow

[PNW Owl model](https://github.com/zjruff/Shiny_PNW-Cnet) relies on [Sox](https://github.com/chirlu/sox) to generate spectrogams. Sox is a C-binary that does not take adavantage of the GPU.  `sox_tensorflow` produces spectrograms closely matching the output of Sox. Comparisons of both the [spectrograms](https://github.com/SchmidtDSE/sox_tensorflow/blob/main/sox_comparison/results/summary.md) and the [pnw-owl-inference](https://github.com/SchmidtDSE/sox_tensorflow/blob/main/sox_comparison/results/model_summary.md) show a near perfect match. The max-pixel difference is +/- 2 and the vast majority of those are in the darkest pixels where there is no signal. 


## Python Infrastructure

### API Dock

**GitHub**: https://github.com/SchmidtDSE/api_dock

API Dock enables proxying requests to multiple remote APIs and databases through a single unified endpoint, using a few simple configuration files.


**Core Features**:
- [CLI](https://github.com/SchmidtDSE/api_dock?tab=readme-ov-file#cli): A CLI for quickly launching FastAPI, or Flask API
- [YAML configuration](https://github.com/SchmidtDSE/api_dock?tab=readme-ov-file#configuration-and-syntax): Human-readable configuration files for defining routes and data sources
- [Multi-API proxying](https://github.com/SchmidtDSE/api_dock?tab=readme-ov-file#remote-configurations): Route requests to different remote APIs based on URL path configuration
- [Database integration](https://github.com/SchmidtDSE/api_dock?tab=readme-ov-file#sql-database-support): Query Parquet files and SQL databases through REST endpoints using DuckDB
- [Query parameters](https://github.com/SchmidtDSE/api_dock?tab=readme-ov-file#url-query-parameters): Declarative filtering, sorting, pagination, and conditional logic through URL parameters


### Cocina

**GitHub**: https://github.com/SchmidtDSE/cocina

Cocina is configuration and job execution framework for Python projects. [soundhub\_model\_runner](https://github.com/SchmidtDSE/soundhub_model_runner) is built entirely around Cocina's job system. Each processing stage (initialize batches, run batch, launch SageMaker jobs, aggregate results) is implemented as a Cocina job with YAML configuration files, creating a pipeline that easily adaptated for processing different models projects without code changes.

