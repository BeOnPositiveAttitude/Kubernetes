Welcome. In this lesson we'll use KEDA to scale worker services based on backlog queued (очереди накопленных задач) in a Redis list. This pattern is useful for an online store under heavy load: orders arrive faster than a worker can process, the Redis list grows, and we need to scale workers based on queue length (not CPU or memory).

<img src="image.png" width="700" height="400"><br>

Conceptually, KEDA watches Redis for the number of items in a list and scales the worker Deployment (or other scalable controller) up or down to match demand. The pieces involved:

- A Kubernetes Secret to store Redis credentials.
- A KEDA TriggerAuthentication to expose secret values to KEDA triggers.
- A KEDA ScaledObject that defines the Redis trigger and HPA behavior.

<img src="image-1.png" width="700" height="400"><br>

These objects work together so KEDA can react to backlog changes and adjust replicas of your worker service automatically.

<img src="image-2.png" width="700" height="400"><br>

Quick reference - what you'll create:

| Resource Type | Purpose | Example / Notes |
| ------------- | ------- | --------------- |
| Secret | Store Redis password (Base64-encoded) | `auth-redis-secret` with `redis_password` |
| TriggerAuthentication | Expose Secret values as parameters to KEDA triggers | Maps `redis_password` => `password` parameter |
| ScaledObject | Configure KEDA trigger and scaling/HPA behavior | `redis` trigger monitoring `listName: mylist` |

Below is a minimal combined manifest including all three objects. It shows how to provide the Redis password, how TriggerAuthentication exposes it to KEDA, and how ScaledObject configures the `redis` trigger and advanced HPA behavior.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: auth-redis-secret
type: Opaque
data:
  redis_password: amhibm9pdWhramo=
---
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: keda-trigger-auth-redis-secret
spec:
  secretTargetRef:
  - parameter: password
    name: auth-redis-secret
    key: redis_password
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: redis-scaledobject
spec:
  minReplicaCount: 1
  scaleTargetRef:
    name: nginx
  triggers:
  - type: redis
    metadata:
      address: redis.default.svc.cluster.local:6379
      listName: mylist
      listLength: "10"
    authenticationRef:
      name: keda-trigger-auth-redis-secret
  advanced:    # Advanced HPA behavior settings
    horizontalPodAutoscalerConfig:
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 20  # Wait 20s before attempting scale-down actions
          policies:
          - type: Percent
            value: 50  # Scale down by up to 50% of current pods
            periodSeconds: 20
        scaleUp:
          stabilizationWindowSeconds: 0   # No stabilization window for scaling up
          policies:
          - type: Percent
            value: 100  # Scale up by up to 100% of current pods
            periodSeconds: 15
```

Base64-encoding Secrets only obfuscates (запутывать, затемнять, скрывать от прямого прочтения) values; it is not secure by itself. For production, use a proper secret-management solution such as `sealed-secrets`, external secret stores, or your cloud provider's secret manager.

### Important fields explained (туть)

* Secret (`auth-redis-secret`)
  * `redis_password` must be Base64-encoded in the Secret and referenced by TriggerAuthentication.
* TriggerAuthentication (`keda-trigger-auth-redis-secret`)
  * Maps the secret key to a trigger parameter. In this manifest, it exposes the secret as the `password` parameter for the Redis trigger.
* ScaledObject (`redis-scaledobject`)
  * `scaleTargetRef.name` must match the target Kubernetes object you want to scale (Deployment, StatefulSet, etc.). The example uses `nginx` as a placeholder — replace it with your worker Deployment name.
  * Trigger type `redis` monitors the Redis list specified under `listName: mylist`.
  * `listLength: "10"` defines the threshold used by the scaler: when the list length exceeds this value, KEDA will consider scaling up.
  * `address` should point to your Redis service using the Kubernetes DNS format: `service.namespace.svc.cluster.local:6379`.
  * `advanced.horizontalPodAutoscalerConfig.behavior` controls scaling velocity:
    * scaleUp: here allows up to 100% increase (doubling pods) every 15s.
    * scaleDown: more conservative — up to 50% reduction every 20s with a 20s stabilization window to avoid flapping.

Best practices and tips

* Tune `listLength`, `minReplicaCount`, and HPA `behavior` according to processing time per item and acceptable latency.
* If Redis is externally hosted, ensure network connectivity and correct `address` format.
* Test scaling in a staging environment first to observe real-world scaling behavior before production roll-out.

Additional resources

* KEDA: [https://keda.sh/](https://keda.sh/)
* Redis: [https://redis.io/](https://redis.io/)
* Kubernetes HPA docs: [https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
* Sealed Secrets (example secret solution): [https://github.com/bitnami-labs/sealed-secrets](https://github.com/bitnami-labs/sealed-secrets)

Make sure `scaleTargetRef.name` matches your actual Deployment/scale target and that KEDA has permission to scale it. Misconfigured names or RBAC can prevent scaling from taking effect.

> [card] [Watch Video](https://learn.kodekloud.com/user/courses/kubernetes-autoscaling/module/c218f836-7d7e-425b-a8b7-0148914eb040/lesson/98ed3d60-da87-4a6c-8707-4cafeaa438bc)

> [card] [Practice Lab](https://learn.kodekloud.com/user/courses/kubernetes-autoscaling/module/c218f836-7d7e-425b-a8b7-0148914eb040/lesson/0d8d4bf3-7106-4fbe-ad85-e38e8d7a8902)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.