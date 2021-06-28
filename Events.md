# DockerHub Events

Events related to DockerHub.

|       Event Name       | Description                                                                                           |
| :--------------------: | ----------------------------------------------------------------------------------------------------- |
| container.image.pushed | An event that is emitted when a DockerHub webhook API call is received and validated by the kube-bot. |

# Kubernetes Events

Events related to Kubernetes.

|            Event Name            | Description                                                                                                                             |
| :------------------------------: | --------------------------------------------------------------------------------------------------------------------------------------- |
| kubernetes.deployment.processing | An event that is emitted when the KubernetesService successfully processes and deploys the deployment update in the Kubernetes cluster. |
| kubernetes.deployment.succeeded  | An event that is emitted when the deployment update in the Kubernetes cluster is successful.                                            |
|   kubernetes.deployment.failed   | An event that is emitted when the deployment update in the Kubernetes cluster is not successful.                                        |
