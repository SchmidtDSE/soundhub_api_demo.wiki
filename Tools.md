# Tools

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

### Soundhub Utils

**GitHub**: https://github.com/SchmidtDSE/soundhub_utils

Core audio processing utilities library that provides unified I/O across multiple storage platforms and standardized spectrogram generation. This is the foundational audio processing layer used throughout the SoundHub ecosystem.

**Key Capabilities**:
- **Multi-platform I/O**: Read audio files from S3, Google Cloud Storage, HTTPS URLs, and local filesystems through a unified interface
- **Partial FLAC support**: Time-range audio extraction without downloading entire files
- **Multiple backends**: Spectrogram generation using TensorFlow, PyTorch, or librosa
- **Format standardization**: Audio preprocessing, resampling, and format conversion

**Usage in SoundHub**: The model runner pipeline uses `soundhub_utils` for all audio I/O operations, downloading recordings from the SoundHub API's S3 storage and generating spectrograms for model inference. The unified interface allows seamless switching between local development (local files) and production (S3 storage).

### Sox Tensorflow

**GitHub**: https://github.com/SchmidtDSE/sox_tensorflow

GPU-accelerated spectrogram generation that produces spectrograms closely matching the output of the Sox C binary. This tool bridges the gap between traditional Sox-based audio workflows and modern GPU-accelerated processing.

**Key Features**:
- **Sox compatibility**: Generates spectrograms that match Sox C binary output with high fidelity
- **GPU acceleration**: Uses TensorFlow for faster processing on GPU hardware
- **Parameter matching**: Supports Sox-style STFT parameters and dynamic range settings
- **Legacy support**: Maintains compatibility with existing Sox-based model training pipelines

**Usage in SoundHub**: While the current PNW Owl model pipeline primarily uses the TensorFlow backend in `soundhub_utils`, Sox Tensorflow provides an alternative for models that were specifically trained on Sox-generated spectrograms, ensuring consistent preprocessing between training and inference.

## Python Infrastructure

### API Dock

**GitHub**: https://github.com/SchmidtDSE/api_dock

Flexible API gateway that enables proxying requests to multiple remote APIs and databases through a single unified endpoint. API Dock is the foundation that allows the SoundHub API extension to seamlessly integrate new model results with the existing Wildlife SoundHub API.

**Core Features**:
- **Multi-API proxying**: Route requests to different remote APIs based on URL path configuration
- **Database integration**: Query Parquet files and SQL databases through REST endpoints using DuckDB
- **Cloud storage support**: Native support for S3, Google Cloud Storage, HTTPS, and local files
- **YAML configuration**: Human-readable configuration files for defining routes and data sources
- **Query parameters**: Declarative filtering, sorting, pagination, and conditional logic through URL parameters

**Usage in SoundHub**: The API extension (`api/`) uses API Dock to create a versioned proxy that routes `/core/latest/` requests to the original SoundHub API while serving PNW Owl detection results from S3 Parquet files through `/owl/latest/` endpoints. This architecture allows adding new model results without modifying the core SoundHub infrastructure.

### Cocina

**GitHub**: https://github.com/SchmidtDSE/cocina

Sophisticated configuration management and job execution framework for structured Python projects. Cocina separates configuration from code, enabling the same scripts to run in different environments with different parameters through external YAML configuration.

**Architecture**:
- **ConfigHandler**: Manages project constants and environment-specific configuration
- **ConfigArgs**: Loads job-specific configurations with structured argument access
- **CLI System**: Professional command-line interface for project initialization and job execution
- **Environment support**: Override configurations for different deployment environments (test, prod)

**Usage in SoundHub**: The model runner pipeline (`soundhub_model_runner/`) is built entirely around Cocina's job system. Each processing stage (initialize batches, run batch, launch SageMaker jobs, aggregate results) is implemented as a Cocina job with YAML configuration files. This allows the same code to process different projects, use different batch sizes, and deploy to different AWS environments simply by changing configuration parameters.

**Example Integration**:
```bash
# Run with test configuration (small batches, limited processing)
pixi run cocina job owl.run_batch --env test PROJECT_ID=1 BATCH_INDEX=0

# Run with production configuration (large batches, full processing)
pixi run cocina job owl.run_batch --env prod PROJECT_ID=1 BATCH_INDEX=0
```

The configuration-driven approach makes the pipeline highly maintainable and allows easy adaptation for processing different acoustic models or SoundHub projects without code changes.