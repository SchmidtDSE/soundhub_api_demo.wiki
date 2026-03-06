ical Design

---

**Related Resources:**

- Wildlife Soundhub: https://dev.wildlifesoundhub.org
- Wildlife Soundhub API: https://api.dev.wildlifesoundhub.org
- Wildlife Soundhub API Docs: https://api.dev.wildlifesoundhub.org/docs
- DSE Wildlife Sound Hub API Proxy: https://eshpezgjnn.us-west-2.awsapprunner.com
- DSE Wildlife Sound Hub API Proxy (codebase): https://github.com/SchmidtDSE/soundhub_api_demo
- Soundhub Model Runner: https://github.com/SchmidtDSE/soundhub_model_runner
- Soundhub Utils: https://github.com/SchmidtDSE/soundhub_utils
- API Dock (tool for configuring api/database-proxies): https://github.com/SchmidtDSE/api_dock
- Cocina (python job and configuation management tool): https://github.com/SchmidtDSE/cocina
- Sox Tensorflow (sox-style spectrograms on a GPU): https://github.com/SchmidtDSE/sox_tensorflow

---

## Overview

[Wildlife Soundhub](https://dev.wildlifesoundhub.org) is a comprehensive platform for managing and analyzing wildlife sound recordings. The tool is powered by an [API](https://api.dev.wildlifesoundhub.org/docs) which manages project data, recordings, and detections of various species. "Detections" are generated using [birdnet](https://birdnet.cornell.edu). This technical design document describes how to expand this ecosystem by running new bioacoustic models and extending the API to serve additional detection results. In particular, we demonstrate the integration of the [Pacific Northwest Owl Model](https://www.sciencedirect.com/science/article/pii/S2352711023001693), though these methodologies can be applied to incorporate other models.

The implementation consists of two main components:

1. **Model Inference Pipeline**: [soundhub\_model\_runner](https://github.com/SchmidtDSE/soundhub_model_runner) runs the PNW Owl model over thousands of hours of SoundHub recordings. Processing is managed by AWS SageMaker for scalable execution.  This codebase is easily extendable and can be used to run additional models.

2. **API Extension**: We proxy and extend the Wildlife SoundHub API using [api_dock](https://github.com/SchmidtDSE/api_dock), creating a versioned API that adds PNW Owl detections alongside the existing BirdNET results. The [extended API](https://github.com/SchmidtDSE/soundhub_api_demo) is available on GitHub and deployed using AWS App Runner.

## Table of Contents

- [Inference Pipeline](#inference)
  - [Configuration](#inference-config)
  - [Local Execution](#inference-local)
  - [AWS SageMaker Deployment](#inference-sagemaker)
- [API Proxy Extension](#api)
  - [Configuration](#api-config)
  - [Local Development](#api-local)
  - [AWS App Runner Deployment](#api-apprunner)
- [Tools](#tools)
  - [Audio Processing](#audio-processing)
  - [Python Infrastructure](#python-infrastructure)

---

## Inference Pipeline {#inference}

The inference pipeline processes wildlife sound recordings through the Pacific Northwest Owl classification model. The system is built around a three-stage workflow managed by [Cocina](https://github.com/SchmidtDSE/cocina):

1. **Initialize Batches**: Query the SoundHub API to retrieve recording metadata and split into processing batches
2. **Launch SageMaker Jobs**: Deploy batch processing to AWS SageMaker for scalable execution
3. **Aggregate Results**: Combine results from all batches into a consolidated parquet file

### Configuration {#inference-config}

The pipeline is configured through YAML files in the `config/` directory:

- **`config/config.yaml`**: Global settings including model paths, audio processing parameters, and spectrogram generation settings
- **`config/args/owl/*.yaml`**: Job-specific configurations for each of the four processing stages

Key configuration parameters:

```yaml
# Audio processing
SEGMENT_DURATION: 12.0          # Model expects 12-second segments
TARGET_SAMPLE_RATE: 8000        # Model expects 8kHz audio
SPECTROGRAM_SHAPE: [257, 1000]  # Height x Width expected by model

# Processing stages
env:
  test:
    PROJECT_ID: 1
    BATCH_SIZE: 5               # Recordings per batch (test)
    MAX_BATCHES: 2              # Limit for testing
  prod:
    PROJECT_ID: 1
    BATCH_SIZE: 50              # Recordings per batch (production)
    MAX_BATCHES: null           # Process all recordings
```

### Local Execution {#inference-local}

For development and testing, the pipeline can be executed locally using Pixi:

```bash
# Set required environment variables
export SOUNDHUB_SESSION_TOKEN="your-token"
export AWS_PROFILE="your-profile"
export TF_USE_LEGACY_KERAS=1  # Required for PNW model compatibility

# Run the complete pipeline
pixi run cocina job owl.initialize_batches --env test
pixi run cocina job owl.run_batch --env test PROJECT_ID=1 BATCH_INDEX=0
```

### AWS SageMaker Deployment {#inference-sagemaker}

For large-scale processing, the pipeline leverages AWS SageMaker Processing Jobs:

```bash
# Launch all batches on SageMaker
pixi run cocina job owl.initialize_batches --env prod
pixi run cocina job owl.launch_batch_jobs --env prod
```

The system automatically:

1. Builds and pushes a Docker image to Amazon ECR
2. Creates individual SageMaker jobs for each batch
3. Processes batches in parallel across multiple instances
4. Saves results to S3 for aggregation

**Monitoring Resources**:
- [SageMaker Processing Jobs Console](https://console.aws.amazon.com/sagemaker/home?region=us-west-2#/processing-jobs)
- [CloudWatch Logs](https://console.aws.amazon.com/cloudwatch/home?region=us-west-2#logsV2:log-groups/log-group/$252Faws$252Fsagemaker$252FProcessingJobs)

---

## API Proxy Extension {#api}

The API extension creates a versioned proxy that adds Pacific Northwest Owl detections to the existing Wildlife SoundHub API. Built using [api_dock](https://github.com/SchmidtDSE/api_dock), it provides a seamless interface that maintains compatibility with the core API while adding new model results.

### Configuration {#api-config}

The API proxy is configured through api_dock configuration files in `api_dock_config/`:

In particular,  `api_dock_config/config.yaml` contains: 

```yaml
# api_dock_config/config.yaml

...

remotes:
  - core

databases:
  - owl
```



This configuration creates two endpoints:

- **Core API**: `/core/latest/` - Proxies all requests to original SoundHub API
- **OWL API**: `/owl/latest/` - Serves PNW Owl detections from parquet results

Whose configuration files are `api_dock_config/remotes/core/` and `api_dock_config/remotes/owl/`, respectively.

The Core-API config simply points to the wildlife soundhub api:

```yaml
# api_dock_config/remotes/core/0.5.0.yaml
name: core
description: "Soundhub API [Version 0.5.0]: includes birdnet model"
authors:
  - https://gif.berkeley.edu/
url: https://api.dev.wildlifesoundhub.org
````

The OWL-API config creates two routes:

- `/owl/latest/recordings/{{recording_id}}/detections/`
- `/owl/latest/detections/`

Additional sorting and filtering can be managed through url-query-params.  For example,
hitting `/owl/latest/recordings/{{recording_id}}/detections?confidence=0.9&sort=confidence&direction=desc` will query

```sql
SELECT DETECTIONS_TABLE.* FROM DETECTIONS_TABLE 
  WHERE DETECTIONS_TABLE.recording_id = {{recording_id}}
  AND DETECTIONS_TABLE.confidence >= {{confidence}}
  ORDER BY confidence DESC
```

Here is the relevant part of the config file:

```yaml
# api_dock_config/remotes/owl/0.1.yaml

...

routes:
  - route: /recordings/{{recording_id}}/detections/
    sql: SELECT [[detections]].* FROM [[detections]] WHERE [[detections]].recording_id = {{cookies.bc}}
    query_params:
      - confidence:
          sql: "[[detections]].confidence >= {{confidence}}"
      - scientific_name:
          sql: "UPPER([[detections]].scientific_name) = UPPER('{{scientific_name}}')"
      - common_name:
          sql: "UPPER([[detections]].common_name) = UPPER('{{common_name}}')"
      - rank:
          sql: "[[detections]].rank = {{rank}}"
      - start_time:
          sql: "[[detections]].start_time >= {{start_time}}"
      - end_time:
          sql: "[[detections]].end_time <= {{end_time}}"
  - route: detections/{{id}}
    sql: SELECT [[detections]].* FROM [[detections]] WHERE [[detections]].id = {{id}}

query_params:
  - sort:
      sql_append: ORDER BY {{sort}} {{direction}}
  - direction:
      default: ASC
  - offset:
      sql_append: OFFSET {{offset}}
  - limit:
      sql_append: LIMIT {{limit}}
```


### Local Development {#api-local}

For local development and testing:

```bash
# Start local FastAPI server
pixi run api_dock start --port 8080

# Test endpoints
curl "http://localhost:8080/core/latest/projects"
curl "http://localhost:8080/owl/latest/recordings/123/detections?limit=10"
```

**Docker Development**:
```bash
# Build local image
docker buildx build --platform=linux/amd64 -t soundhub-api:local .

# Run with AWS credentials for S3 access
docker run -p 8080:8080 \
  -e AWS_ACCESS_KEY_ID="$AWS_ACCESS_KEY_ID" \
  -e AWS_SECRET_ACCESS_KEY="$AWS_SECRET_ACCESS_KEY" \
  soundhub-api:local
```

### AWS App Runner Deployment {#api-apprunner}

The production API is deployed on AWS App Runner for automatic scaling and managed infrastructure:

```bash
# Deploy to App Runner
./deploy.sh
```

The deployment script:
1. Creates ECR repository if needed
2. Builds Docker image with `--platform=linux/amd64`
3. Pushes image to ECR
4. Creates or updates App Runner service
5. Waits for deployment confirmation

**Production Endpoint**: https://eshpezgjnn.us-west-2.awsapprunner.com

**Service Management**:
```bash
# Get service status
aws apprunner describe-service --service-arn $SERVICE_ARN --region us-west-2

# Pause service (stops compute costs)
aws apprunner pause-service --service-arn $SERVICE_ARN --region us-west-2

# Resume service
aws apprunner resume-service --service-arn $SERVICE_ARN --region us-west-2
```

**API Endpoints**:
- **Base API**: https://eshpezgjnn.us-west-2.awsapprunner.com
- **Core SoundHub API**: https://eshpezgjnn.us-west-2.awsapprunner.com/core/latest
- **PNW Owl Detections**: https://eshpezgjnn.us-west-2.awsapprunner.com/owl/latest

**Example Usage**:
```bash
# Get PNW Owl detections for a recording
curl "https://eshpezgjnn.us-west-2.awsapprunner.com/owl/latest/recordings/3/detections?limit=5&sort=confidence&direction=desc"
```

**Cost Considerations**:
- **Active** (0.5 vCPU, 1 GB): ~$15-25/month
- **Paused**: $0 compute cost, minimal ECR storage cost (<$1/month)
