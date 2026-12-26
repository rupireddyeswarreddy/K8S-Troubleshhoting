ImagePullBackOff

When a kubelet starts creating containers for a Pod using a container runtime, it might be possible the container is in Waiting state because of ImagePullBackOff.

The status ImagePullBackOff means that a container could not start because Kubernetes could not pull a container image (for reasons such as invalid image name, or pulling from a private registry without imagePullSecret). The BackOff part indicates that Kubernetes will keep trying to pull the image, with an increasing back-off delay.

Kubernetes raises the delay between each attempt until it reaches a compiled-in limit, which is 300 seconds (5 minutes).

ErrImagePull: Appears right after a pull attempt fails due to issues like a wrong image name/tag, missing registry credentials, or network/rate-limit errors.

ImagePullBackOff: Appears once Kubernetes enters a retry loop, waiting progressively longer between attempts (up to a cap) before trying to pull the image again.
