## Homework 10 Kubernetes and Model Serving

In this homework we deploy the same lead-scoring API from Homework 5 to a local Kubernetes cluster created with kind. The 2026 release fixes the image tag, application port, service selector, resource requests, and HPA bounds. The checked-in manifests are executable starting points; there are no references to the 2025 directory or to a prior model.

**Q1:** conversion_probability = 0.770 (response was 0.769799)

**Q2:** setup check, not graded

- kind version 0.33.0
- kubectl client v1.36.1, kustomize v5.8.1

**Q3:** Pod

**Q4:** ClusterIP

**Q5:** kind load docker-image

**Q6:** 9696

**Q7:** app:subscription

**Q8:** 3

**Q9:** To me, the most practical idea in this module is using protobuf and compiling it separately. The gateway only needs the protobuf files, not the whole tensorflow library, which is much heavier. I actually saw this when i ran the gateway and `tf.make_tensor_proto` was not there, so i had to use the proto.py file instead, and that made me understand why we don't need tensorflow in the gateway image.

I also think kubernetes is a great system. We build the docker image locally, then deploy it with a deployment and a service, and kubernetes takes care of restarting the pods and the networking for us. But i learned we still have to set the memory and cpu limits ourselves, because my gateway kept getting killed until i raised the memory.

Plus i think testing everything locally first is a great move, with docker, docker-compose and kind, to make sure it all works before we deploy it somewhere else.

**Learning in public:** POST LINK HERE
