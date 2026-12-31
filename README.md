# Awesome Production ML

> Curated list of tools, frameworks, and resources for building, deploying, and monitoring machine learning systems in production.

## Contents

- [ML Pipelines & Orchestration](#ml-pipelines--orchestration)
- [Model Serving](#model-serving)
- [Feature Stores](#feature-stores)
- [Experiment Tracking](#experiment-tracking)
- [ML Platforms](#ml-platforms)
- [Monitoring & Observability](#monitoring--observability)
- [Data Validation](#data-validation)
- [CI/CD for ML](#cicd-for-ml)
- [Infrastructure & Deployment](#infrastructure--deployment)
- [Books](#books)
- [Courses](#courses)

## ML Pipelines & Orchestration

- [Kubeflow](https://www.kubeflow.org/) - ML workflow platform on Kubernetes
- [Apache Airflow](https://airflow.apache.org/) - Programmatic workflow orchestration
- [Prefect](https://www.prefect.io/) - Modern workflow orchestration
- [Dagster](https://dagster.io/) - Data orchestrator for ML pipelines
- [Flyte](https://flyte.org/) - Workflow automation platform
- [ZenML](https://zenml.io/) - MLOps framework for reproducible pipelines
- [Metaflow](https://metaflow.org/) - Framework for real-life data science
- [MLflow Pipelines](https://mlflow.org/docs/latest/pipelines.html) - MLflow's pipeline framework

## Model Serving

- [BentoML](https://www.bentoml.com/) - Unified model serving framework
- [Triton Inference Server](https://developer.nvidia.com/triton-inference-server) - NVIDIA's production inference server
- [TorchServe](https://pytorch.org/serve/) - PyTorch model serving
- [TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving) - TF model serving
- [FastAPI](https://fastapi.tiangolo.com/) - Python web framework for ML APIs
- [Seldon Core](https://www.seldon.io/) - MLOps for Kubernetes
- [Ray Serve](https://docs.ray.io/en/latest/serve/index.html) - Scalable model serving

## Feature Stores

- [Feast](https://feast.dev/) - Open-source feature store
- [Tecton](https://www.tecton.ai/) - Enterprise feature platform
- [Hopsworks](https://www.hopsworks.ai/) - Feature store + ML platform

## Experiment Tracking

- [MLflow Tracking](https://mlflow.org/docs/latest/tracking.html) - Log parameters, metrics, artifacts
- [Weights & Biases](https://wandb.ai/) - Experiment tracking and visualization
- [Neptune.ai](https://neptune.ai/) - Metadata store for MLOps
- [Comet](https://www.comet.com/) - Experiment tracking and optimization
- [DVC](https://dvc.org/) - Data and model version control
- [Sacred](https://github.com/IDSIA/sacred) - Experiment configuration and logging

## ML Platforms

- [Kubeflow](https://www.kubeflow.org/) - ML toolkit for Kubernetes
- [H2O AI Cloud](https://h2o.ai/platform/) - Enterprise AI platform
- [DataRobot](https://www.datarobot.com/) - Automated ML platform
- [Valohai](https://valohai.com/) - MLOps platform
- [DagsHub](https://dagshub.com/) - ML platform with tracking and collaboration

## Monitoring & Observability

- [Evidently AI](https://www.evidentlyai.com/) - ML monitoring and testing
- [WhyLabs](https://www.whylabs.ai/) - AI observability platform
- [Great Expectations](https://greatexpectations.io/) - Data quality validation
- [Prometheus](https://prometheus.io/) - Metrics collection and alerting (for ML infra)
- [Grafana](https://grafana.com/) - Monitoring dashboards
- [NannyML](https://www.nannyml.com/) - Post-deployment monitoring
- [Alibi Detect](https://github.com/SeldonIO/alibi-detect) - Drift detection

## Data Validation

- [Great Expectations](https://greatexpectations.io/) - Data quality tool
- [Pandera](https://pandera.readthedocs.io/) - DataFrame validation
- [TensorFlow Data Validation](https://www.tensorflow.org/tfx/guide/tfdv) - Data validation for ML
- [Deequ](https://github.com/awslabs/deequ) - Data quality on Spark

## CI/CD for ML

- [GitHub Actions](https://github.com/features/actions) - CI/CD with ML workflow templates
- [GitLab CI](https://docs.gitlab.com/ee/ci/) - Built-in CI/CD
- [Jenkins](https://www.jenkins.io/) - Automation server
- [CircleCI](https://circleci.com/) - CI/CD platform
- [CML](https://cml.dev/) - Continuous Machine Learning
- [Zipline](https://zipline.fast/) - Managed Linux runners for GitHub Actions

## Infrastructure & Deployment

- [Docker](https://www.docker.com/) - Containerization
- [Kubernetes](https://kubernetes.io/) - Container orchestration
- [Helm](https://helm.sh/) - Kubernetes package manager
- [Terraform](https://www.terraform.io/) - Infrastructure as code
- [Pulumi](https://www.pulumi.com/) - IaC with general-purpose languages
- [AWS SageMaker](https://aws.amazon.com/sagemaker/) - Managed ML service
- [Vertex AI](https://cloud.google.com/vertex-ai) - GCP ML platform
- [Azure ML](https://azure.microsoft.com/products/machine-learning/) - Azure ML service

## Books

- [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107952/) - Chip Huyen
- [Building Machine Learning Pipelines](https://www.oreilly.com/library/view/building-machine-learning/9781492053187/) - Hannes Hapke & Catherine Nelson
- [Machine Learning Engineering](https://www.mlebook.com/) - Andriy Burkov
- [The ML Test Score](https://research.google/pubs/pub46555/) - Google's ML testing framework
- [Introducing MLOps](https://www.oreilly.com/library/view/introducing-mlops/9781492083283/) - Mark Treveil

## Courses

- [Made With ML MLOps Course](https://madewithml.com/courses/mlops/)
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/)
- [DataTalks.Club MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp)
- [Chip Huyen's ML Systems Design](https://huyenchip.com/machine-learning-systems-design/toc.html)

## Contributing

Contributions welcome! Submit a PR or open an issue.

## License

MIT
