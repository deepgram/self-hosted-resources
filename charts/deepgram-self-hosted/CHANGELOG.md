# Changelog

All notable changes to this Helm chart will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## [0.51.0] - 2026-12-16

### Upgrade Required

- **Existing Aura-1, Aura-2, and Flux TTS deployments need the new watermarker model file before upgrading to `release-261216`.** Engine `release-261216` loads the newest watermarker model on the models volume, and ignores `watermarker_uuid`. It loads only the new single-file watermarker package, so the watermarker you already have is not enough. The previously delivered Flux TTS watermarker `2c4e7068-5d1d-4425-a207-b2f221fabe79` uses an older embedder format (`.pt`) that this release cannot load. Engine also now watermarks Aura-1 and Aura-2, so they need a watermarker too. With `fluxTts.enabled: true` or `aura2` configured, and no loadable new watermarker file on the volume, the Engine pod fails at startup and crash-loops. An Engine serving Aura-1 starts, but shuts down on its first Aura-1 request; Kubernetes restarts the container, and the next Aura-1 request shuts it down again. With `tts = true` set under `[preload_models]` in the Engine configuration, it fails at startup instead. Download the new watermarker model file (`watermarker.cade16db.dgv2` for Flux TTS; `watermarker.cade16db.dg` or `.dgv2` for Aura-1 and Aura-2, matching the format of your other Aura model files) into your models volume before you change the image tag, using the model links from your Deepgram Account Representative. Keep the old file in place if you might roll back to an earlier release. Deployments that do not use TTS are unaffected. No chart values change.

### Added

- Added `api.server.sanitizeCallbacks` and `api.server.sanitizeDownloads`, rendered as `sanitize_callbacks` and `sanitize_downloads` under `[server]` in the API configuration. They control whether the API connects only to public addresses for callback URLs and for media or text fetched from a `{"url": ...}` request body. The API now turns both checks on by default (they were off in releases up to `release-261201`), so a callback or fetch URL on your own network gets a 400 after you upgrade the API. Set the value to `false` to allow those URLs. Both default to empty, which renders nothing and keeps the API default.
- Added `engine.modelManager.volumes.aws.efs.storageAnnotations` and `engine.modelManager.volumes.aws.efs.jobAnnotations`. `storageAnnotations` are added to the EFS StorageClass, PersistentVolume, and PersistentVolumeClaim. `jobAnnotations` are added to the model download Job's Helm hook annotations and override them when a key matches. Both default to empty, so existing deployments are unaffected.
- Added the `10-aws-argocd.values.yaml` sample for deploying with Argo CD. Argo CD runs the model download Job's Helm `post-install`/`post-upgrade` hook as a PostSync hook, after workloads are healthy, so on an empty volume Engine can wait on models that are never downloaded. The sample uses these annotations to make the Job an Argo CD Sync hook and orders storage, the download Job, and workloads with sync waves.
- Added `fluxTts.taggerMaxBatchSize`, rendered as `tagger_max_batch_size` under `[flux_tts]` in the Engine configuration when both it and `fluxTts.taggerUuid` are set. It sets the widest batch the text normalization tagger assembles; Engine defaults to 8, and matching `fluxTts.maxBatchSize` is a reasonable starting point. Requires `release-261110` or later. Defaults to empty, which renders nothing.

### Changed

- `fluxTts.watermarkerUuid` is deprecated and no longer required. Engine `release-261216` or later loads the newest watermarker model delivered with the Flux TTS model bundle, ignores `watermarker_uuid`, and logs a warning if it is set. The chart no longer fails at render time when `fluxTts.enabled` is `true` and the value is empty, and it renders `watermarker_uuid` only when the value is set. Remove `fluxTts.watermarkerUuid` from your values when you upgrade to `release-261216` or later. If you run an Engine release before `release-261216`, keep it set: those releases still require the watermarker UUID.
- Removed the stale watermarker model UUID pin `2c4e7068-5d1d-4425-a207-b2f221fabe79` from `samples/08-flux-tts-setup.values.yaml` and the `engine.flux-tts.toml` config variants. The sample now requires `release-261216` or later.
- Updated default container tags to the December 2026 release (`release-261216`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-december-2026-release-261216) for additional details.

## [0.50.0] - 2026-12-01

### Added

- Added Azure Files NFS as a model storage option for AKS, with automatic model management. Set `engine.modelManager.volumes.azure.files.enabled` to `true` and the chart creates an Azure Files StorageClass (`file.csi.azure.com`, NFS, `Retain` reclaim policy) and a `ReadWriteMany` PersistentVolumeClaim, then runs a post-install and post-upgrade Job that downloads the links in `engine.modelManager.models.add` and removes those in `engine.modelManager.models.remove`, the same way the AWS EFS option does. Configure the share with `storageCapacity` (default `100Gi`, the Premium minimum), `forceDownload`, `storageClass.skuName` (default `Premium_LRS`), `storageClass.mountOptions`, and `storageClass.create` or `storageClass.name` to use an existing StorageClass. The `Retain` reclaim policy keeps the file share if its claim is deleted, but `helm uninstall` deletes the claim, so a later install provisions a new, empty share and the old one keeps billing until you delete its PersistentVolume and file share. Disabled by default, so existing deployments are unaffected.
- Added the `09-basic-setup-azure.values.yaml` sample for AKS.
- The Azure Files model download Job retries failed downloads (`backoffLimit: 3`), resumes interrupted transfers with `wget -c`, and fails the Job when a download fails. Files are written as `<name>.part` and renamed once complete.

### Changed

- Updated default container tags to the December 2026 release (`release-261201`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-december-2026-release-261201) for additional details.
- The `engine.modelManager.volumes` validation now accepts `azure.files.enabled` and still requires exactly one volume option to be enabled.

### Fixed

- The AWS EFS model download Job now fails when a download fails. Previously it continued past a failed `wget`, reported success, and left a partial file at the model's final path, which later runs skipped unless `forceDownload` was set. The Job now matches the Azure Files Job: files are written as `<name>.part` and renamed once complete, interrupted transfers resume with `wget -c`, and failed downloads are retried (`backoffLimit: 3`).
- Corrected the `engine.halfPrecision.state` documentation: the valid values are `"enabled"`, `"disabled"`, and `"auto"` (it said `"enable"`).
- The AKS sample (`09-basic-setup-azure.values.yaml`) sets `gpu-operator.toolkit.version` to `v1.17.8-ubi8`. The default `v1.15.0-ubi8` does not register the `nvidia` runtime with the containerd 2.x used by current AKS node images, leaving GPU Operator pods stuck with `no runtime for "nvidia" is configured`. The chart default is unchanged for other platforms.


## [0.49.0] - 2026-11-10

### Added

- Added `fluxTts.taggerUuid`, rendered as `tagger_uuid` under `[flux_tts]` in the Engine configuration when set, for Flux TTS models that use a text normalization tagger. Requires `release-261110` or later. Defaults to empty, which renders nothing, so existing Flux TTS deployments are unaffected.
- Added `api.server.requestTimeout` and `api.server.callbackRequestTimeout`, rendered as `request_timeout` and `callback_request_timeout` under `[server]` in the API configuration. `requestTimeout` bounds a pre-recorded request without a callback end to end (the API returns 504 when it expires) and each attempt of a pre-recorded transcription or text intelligence request from the API to an Engine (not streaming or non-callback TTS requests); `callbackRequestTimeout` bounds processing of a callback request, not delivery (for TTS, until the Engine starts returning audio), and falls back to `requestTimeout`. Pre-recorded transcription and text intelligence requests to an Engine within a callback job are still bounded by `requestTimeout`, so raise `requestTimeout` for long recordings. Both default to empty, which renders nothing and keeps the API default of 3600 seconds, so upgrades are a no-op unless set.

### Changed

- Updated default container tags to the November 2026 release (`release-261110`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-november-2026-release-261110) for additional details.
- Updated sample cluster configuration files to use Kubernetes 1.37 (previously 1.35)
- Switched the `control-plane-node-group` in all AWS sample cluster configurations to Ubuntu 26.04 (`amiFamily: Ubuntu2604`). GPU, API, and License Proxy node groups remain on Amazon Linux 2023. Creating a cluster from these samples now requires `eksctl` 0.226.0 or later.

### Fixed

- The `01-basic-setup-aws` and `07-basic-setup-aws-airgapped` sample cluster configurations can be created again. Their `control-plane-node-group` used `Ubuntu2204`, and Canonical does not publish Ubuntu 22.04 EKS node images for Kubernetes 1.33 or later, so eksctl could not find a node image for it.
- Corrected the documented response when every Engine pod is at `engine.concurrencyLimit.activeRequests`: the API returns `503 Service Unavailable` once its retries are exhausted (or `504` if a pre-recorded request's timeout expires first), not `429 Too Many Requests`. Alerting or retry logic keyed on 429 will not see these rejections. No chart behavior changes.


## [0.48.0] - 2026-10-20

### Upgrade Required

- **Existing Flux STT deployments need new Flux model files before upgrading.** Engine in `release-261020` runs Flux STT on a new runtime that loads only the `.dgv2` Flux model files (`flux-general-en.<uuid>.dgv2`, `flux-general-multi.<uuid>.dgv2`). The new runtime does not use previously delivered `.dg` Flux files: with only a `.dg` file present and `engine.flux.enabled: true`, the Engine pod exits at startup with `Can't find Flux model` and crash-loops. Request the new `.dgv2` model file from your Deepgram Account Representative. Deployments that do not enable Flux STT are unaffected. No chart values change.

### Changed

- Updated default container tags to the October 2026 release (`release-261020`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-october-2026-release-261020) for additional details.

## [0.47.0] - 2026-10-01

### Upgrade Required

- **Existing Flux TTS deployments must set `fluxTts.watermarkerUuid` before upgrading.** With `fluxTts.enabled: true`, the chart now fails at render time until this value is set, and that includes `helm upgrade --reuse-values`. Deployments that do not enable Flux TTS are unaffected.
  - The render-time check confirms only that the value is set, not that the watermarker model file is present. Engine will not start Flux TTS without the file, so make sure `watermarker.<uuid>.dgv2` is in your models volume alongside the Flux TTS model before upgrading. If you do not have it, request it from your Deepgram Account Representative. Setting the UUID without the file renders cleanly but leaves the Engine pod crash-looping.

### Added

- Added `fluxTts.watermarkerUuid`, rendered as `watermarker_uuid` under `[flux_tts]` in the Engine configuration. Flux TTS audio is now watermarked, and the watermarker ships as its own model file alongside the Flux TTS model. Required when `fluxTts.enabled` is `true`; see Upgrade Required above. Requires `release-261001` or later.

### Changed

- Updated default container tags to the October 2026 release (`release-261001`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-october-2026-release-261001) for additional details.
- Pinned the watermarker model UUID `2c4e7068-5d1d-4425-a207-b2f221fabe79` in `samples/08-flux-tts-setup.values.yaml` and the `engine.flux-tts.toml` config variants, and raised the Flux TTS minimum release noted there to `release-261001`.

### Fixed

- Fixed API and Engine bypassing the License Proxy when `billing.enabled` and `licenseProxy.enabled` were both `true`. Previously the `billing` condition took precedence, so API/Engine connected directly to the Billing container and the deployed License Proxy never received traffic even though it was already configured to chain to Billing. API and Engine now route through the License Proxy whenever it is enabled, regardless of `billing.enabled`.

## [0.46.0] - 2026-09-15

### Changed

- Updated default container tags to the September 2026 release (`release-260915`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-september-2026-release-260915) for additional details.
- Raised `gpu-operator.driver.version` from `550.54.15` to `580.173.02`, and set the new `gpu-operator.driver.useOpenKernelModules` to `true`. The Engine image is built against CUDA 13, whose official NVIDIA support begins with the `580` driver branch, and Deepgram requires the **open** kernel modules rather than the proprietary build. Blackwell-generation GPUs are not supported by the proprietary `580` build and will not be visible to the system at all. The same pin was updated in `samples/04-aura-2-setup.values.yaml`, `samples/06-aura-2-polyglot-setup.values.yaml`, and `samples/08-flux-tts-setup.values.yaml`.
  - If the GPU Operator manages your drivers, upgrading reinstalls the driver on every GPU node, which restarts GPU workloads on that node. Plan the upgrade accordingly. If your nodes run a base image with drivers pre-configured and `gpu-operator.driver.enabled` is `false`, verify independently that those nodes meet the `>=580` open-kernel-module requirement.

## [0.45.0] - 2026-09-01

### Added

- Added `api.logFormat`, `engine.logFormat`, `licenseProxy.logFormat`, and `billing.logFormat` to select a container's [log output format](https://developers.deepgram.com/docs/log-formats). Accepts `full`, `compact`, `pretty`, or `json`; an unrecognized value fails at template time rather than crash-looping the pod. Defaults to empty, which leaves each container on its own default (`full`) and renders the same arguments as before. Requires `release-260319` or later.

## [0.44.0] - 2026-08-26

### Changed

- Updated default container tags to the August 2026 release (`release-260826`).
- Updated the pinned Flux TTS model UUID to `f94b1bd5-5f6d-4e41-bbda-b326273386c0` in `samples/08-flux-tts-setup.values.yaml` and the `engine.flux-tts.toml` config variants. This is a new Flux TTS model that adds support for the [expressivity](https://developers.deepgram.com/docs/tts-expressivity) control. Deployments running Flux TTS need the new model file alongside the new Engine image; request it from your Deepgram Account Representative. Leaving the previous UUID in place with the new model causes Flux TTS to fail initialization while the rest of the stack starts normally.

## [0.43.0] - 2026-08-25

### Added

- New `global.fips.enabled` value (default `false`). When enabled, the chart renders `[fips] mode = "enabled"` into `api.toml`, `engine.toml`, `license-proxy.toml`, and `billing.toml`. The `-fips` images do not enable FIPS mode on their own, so a deployment using them without this value runs OpenSSL in standard mode; set the `-fips` image tag on each component in addition to this value. Each service logs `openssl_fips_enabled` and `has_fips_encryption` at startup, and both must be true; a standard image can report `openssl_fips_enabled=true` with `has_fips_encryption=false`. Leaving the value at its `false` default renders no `[fips]` section, so deployments on non-FIPS and pre-FIPS images are unaffected.
- Added render-time validation that rejects `global.fips.enabled` unless every deployed component uses a `-fips` image tag from `release-260728` or later. Standard images are not built for FIPS: depending on the base OS, one either aborts at startup with `Failed to load FIPS provider` (exit 101) or starts and reports `openssl_fips_enabled=true` without providing FIPS-validated crypto. Image tags that are not official Deepgram release tags are left alone, since a private registry may use its own naming.

### Fixed

- The API and License Proxy readiness probes now use `grep -q` instead of `grep --quiet`. BusyBox `grep`, used in the `-fips` images, rejects GNU long options and exits non-zero, so the probes could never pass and the pods never became ready.

## [0.42.0] - 2026-08-12

### Changed

- Updated default container tags to the August 2026 release (`release-260812`). Flux TTS requires this release or later.
- In voice agent deployments, each Engine type's Deployment now tracks a checksum of its own rendered `engine.toml` rather than a shared one, so a config change scoped to one Engine type (e.g. a Flux TTS setting) no longer restarts all three.

### Added

- Added support for Flux TTS, the text-to-speech model served on the `/v2/speak` endpoint. Enable the API endpoint with `api.features.speakV2` (batch) and `api.features.speakV2Streaming` (streaming), both defaulting to `false`. Configure the Engine side with the new `fluxTts` block, which renders a `[flux_tts]` section into the Engine configuration file: set `fluxTts.enabled: true` along with `fluxTts.uuid` to select the model, and `fluxTts.maxBatchSize`, which defaults to `0` and must be set explicitly. There is no safe default: the correct value differs substantially between GPUs, and a value tuned for one will perform badly or exhaust memory on another, so Engine will not start until it is set to a non-zero value. When `agent.enabled` is true, the Flux TTS configuration is applied only to the text-to-speech Engine. Note that `fluxTts` is unrelated to `engine.flux`, which configures Flux turn-based streaming STT.
- Added `samples/08-flux-tts-setup.values.yaml`, a reference Helm values file for a Flux TTS deployment.
- Added `fluxTts.cudaVisibleDevices` to pin the Flux TTS Engine to a specific GPU on multi-GPU nodes, mirroring `aura2.*.cudaVisibleDevices`.
- Added render-time validation for Flux TTS. Invalid configurations fail `helm install`/`helm upgrade` instead of crash-looping pods after rollout: enabling `fluxTts` requires `fluxTts.uuid`, a non-zero `fluxTts.maxBatchSize`, and at least one of `api.features.speakV2`/`speakV2Streaming` (and vice versa); `fluxTts` and `aura2` cannot both be enabled; and `engine.customToml` may not carry its own `[flux_tts]` section.

### Notes

- Flux TTS and Aura-2 are mutually exclusive on a single Engine. Engine refuses to start if both are configured. Deploy them as separate Engine instances, or as separate releases of this chart.
- Flux TTS synthesis workers bind to a single GPU. Requesting more than one GPU for a Flux TTS Engine pod will not increase its capacity; scale out with additional Engine replicas instead.

## [0.41.1] - 2026-07-29

### Fixed

- Chart `0.40.2` set `LD_LIBRARY_PATH` on GPU Engine containers to only the GKE driver directories. Because a Kubernetes env var replaces the image's `ENV` of the same name, this overrode the baked-in value that Engine images prior to `release-260611` rely on to locate their own bundled libraries, and those images failed to start with errors such as `libicui18n.so.74: cannot open shared object file` ([#179](https://github.com/deepgram/self-hosted-resources/issues/179)). The chart now sets the full historical path list (bundled library directories plus the GKE driver directories), restoring pre-`0.40.2` behavior for older images while keeping the GKE fix for `release-260611`+. Directories that do not exist in a given image or environment are ignored by the dynamic linker.

## [0.41.0] - 2026-07-28

### Changed

- Updated default container tags to July 2026 release (`release-260728`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-july-2026-release-260728) for additional details, including the new FIPS 140-3 images.

## [0.40.2] - 2026-07-21

### Fixed

- Engine pods on GKE with Container-Optimized OS crashed on startup with `libcuda.so.1: cannot open shared object file` when using Engine images `release-260611` or newer. GKE's device plugin mounts the host NVIDIA driver at `/usr/local/nvidia` without the NVIDIA container toolkit, and [expects workloads to reference it via `LD_LIBRARY_PATH`](https://cloud.google.com/kubernetes-engine/docs/how-to/gpus#cuda) — a path older Engine images baked in but newer images do not. The chart now sets `LD_LIBRARY_PATH=/usr/local/nvidia/lib64:/usr/local/nvidia/lib` on GPU-enabled Engine containers; this is a no-op in environments where the NVIDIA container toolkit injects the driver libraries. See [discussion #1626](https://github.com/orgs/deepgram/discussions/1626).

## [0.40.1] - 2026-07-17

### Added

- Added `engine.resources.useNvidiaDevicePlugin` (default `false`) to let the NVIDIA device plugin handle GPU allocation for Engine pods instead of mounting all GPUs via `NVIDIA_VISIBLE_DEVICES=all`. When enabled, each Engine pod sees only the GPUs the device plugin assigns it, providing isolated GPU utilization when multiple Engine pods share a node. See the [NVIDIA Kubernetes device plugin](https://github.com/NVIDIA/k8s-device-plugin).

## [0.40.0] - 2026-07-15

### Changed

- Updated default container tags to July 2026 release (`release-260714`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-july-2026-release-260714) for additional details.

## [0.39.0] - 2026-06-30

### Added

- Added the `aws-apn-id` tag (`pc:ajk5xy316takzneuu4ykhhj8c`) across the AWS EKS samples for [AWS Partner Relationship Management (PRM)](https://docs.aws.amazon.com/PRM/latest/aws-prm-onboarding-guide/what-is-service.html) attribution, highly recommended to leave in place. It is applied to the EKS cluster and EC2 nodes via every `*.cluster-config.yaml` (`metadata.tags` and `managedNodeGroups[].tags`); the AWS `*.values.yaml` samples include a commented `service.annotations` example (`aws-load-balancer-additional-resource-tags`) to tag any provisioned load balancer; and `samples/README.md` documents tagging EBS/EFS volumes. All additions are scoped to the AWS sample files (cluster configs and AWS values samples) and the chart's default `values.yaml` and templates are unchanged, so there is no effect on Kubernetes, GCP, on-premises, Docker, or Podman deployments.
- Added `agent.allowInsecureEndpoints` (default `false`) to allow insecure URL schemes (`http`/`ws`) in Voice Agent custom endpoints. Required when the agent must reach a plain-HTTP in-cluster service, such as a self-hosted NIM LLM.
- Added a `voice-agent/aws/self-hosted-llm/` sample demonstrating a Voice Agent on AWS EKS routed to a self-hosted LLM (NVIDIA NIM serving a Nemotron model) running in-cluster, with a companion README walkthrough.
- Added `priorityClassName` to the API, Engine, License Proxy, and Billing components, allowing a Kubernetes [PriorityClass](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/) to be assigned to each component's pods. Defaults to `""` (empty), which omits the field and preserves existing scheduling behavior.
- Added `pdb` support to the API, Engine, License Proxy, and Billing components, allowing a [PodDisruptionBudget](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/#pod-disruption-budgets) to be created for each component's pods. Set `<component>.pdb.enabled: true` along with exactly one of `minAvailable` or `maxUnavailable`. Defaults to `enabled: false`, so no PodDisruptionBudgets are created unless explicitly opted in. When `agent.enabled` is true, one PodDisruptionBudget is created per Engine type (speech-to-text, text-to-speech, end-of-turn).
- Added support for configuring custom annotations on the API, Engine, License Proxy, and Billing `ServiceAccount` resources (`<component>.serviceAccount.annotations`). Defaults to `{}` (no annotations). Enables integrations such as IAM Roles for Service Accounts (IRSA).

### Changed

- Updated default container tags to June 2026 release (`release-260630`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-june-2026-release-260630) for additional details.
- Updated sample cluster configuration files to use Kubernetes 1.35 (previously 1.33)

## [0.38.0] - 2026-06-11

### Changed

- Updated default container tags to June 2026 release (`release-260611`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-june-2026-release-260611) for additional details.

## [0.37.0] - 2026-05-28

### Added

- Re-added `NVIDIA_VISIBLE_DEVICES=all` and `NVIDIA_DRIVER_CAPABILITIES=compute,utility` on Engine pods when GPUs are requested, and on all Docker and Podman compose files. These env vars are no-ops with the `release-260528` Engine image but are required for an upcoming Engine container refactor; setting them now means no configuration change will be required when that refactor ships.

### Changed

- Updated default container tags to May 2026 release (`release-260528`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-may-2026-release-260528) for additional details.

## [0.36.0] - 2026-05-14

### Changed

- Updated default container tags to May 2026 release (`release-260514`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-may-2026-release-260514) for additional details.

## [0.35.1] - 2026-05-01

### Changed

- Removed `NVIDIA_VISIBLE_DEVICES=all` and `NVIDIA_DRIVER_CAPABILITIES=compute,utility` from the Engine deployment template and from all Docker and Podman compose files. The `release-260430` Engine image bakes these env vars into the image, so deployment-side injection is unnecessary and may interact unexpectedly with `CUDA_VISIBLE_DEVICES`. Existing customers who manually added these env vars to their values files or compose overrides can safely remove them.

## [0.35.0] - 2026-04-30

### Added

- Set `NVIDIA_VISIBLE_DEVICES=all` and `NVIDIA_DRIVER_CAPABILITIES=compute,utility` on Engine pods when GPUs are requested. The same env vars were added to all Docker and Podman compose files. (Reverted in `0.35.1` — see notes there.)
- **Aura-2 Speed and Pronunciation Controls require an updated voice-pack model file.** Engine `release-260430` adds support for the `speed` parameter and pronunciation controls on Aura-2 English voices. These features are gated on an updated voice-pack (`2025-04-15.4`, UUID `0ec06c9b-0aa0-44d0-a001-3ec57d32229e`). The chart's sample values files (`04-aura-2-setup`, `05-voice-agent-aws`, `06-aura-2-polyglot-setup`) have referenced this UUID since chart `0.34.0`, but customers running an older voice-pack on disk will receive `400 Bad Request` on `speed=*` requests. Refresh the voice-pack model file in your models directory to enable these features — contact your Deepgram representative for the download link.
- Added `engine.agentOverrides` to support per-engine-type resource overrides when `agent.enabled: true`. Defaults to `gpu: 2` for the `agent-text-to-speech` engine, which is required for Aura-2 TTS. Other engine types continue to use the global `engine.resources` values.
  - **Breaking change for existing Voice Agent deployments:** Upgrading will cause the `agent-text-to-speech` pod to request 2 GPUs by default. If you are not using Aura-2 and want to keep 1 GPU, add the following to your values:
    ```yaml
    engine:
      agentOverrides:
        agent-text-to-speech:
          resources:
            requests:
              gpu: 1
            limits:
              gpu: 1
    ```

### Changed

- Updated default container tags to April 2026 release (`release-260430`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-april-2026-release-260430) for additional details.

### Fixed

- Modified t2c & c2a Aura-2 TTS UUIDs throughout repo to be consistent with latest models.
- Fixed Voice Agent engine deployments where all three engine types (`agent-speech-to-text`, `agent-text-to-speech`, `agent-end-of-turn`) were stuck in `ContainerCreating` due to missing per-type ConfigMaps. Each engine type now gets its own ConfigMap.
- Fixed RBAC role for Voice Agent engine pods to grant access to the per-type ConfigMap names created when `agent.enabled: true`.

## [0.34.0] - 2026-04-16

### Added

- Added Flux STT configuration variants for English (`engine.flux-en.toml`) and Multilingual (`engine.flux-multi.toml`), plus a shared `api.flux.toml`
  - `engine.flux-multi.toml` sets `model_name = "flux-general-multi"` explicitly to load Multilingual Flux instead of English Flux.
- Added `engine.flux.model_name` value to select which Flux model to load. Defaults to `flux-general-en`; set to `flux-general-multi` for the Multilingual model.
- Added `engine.runtimeClassName` value to configure a Kubernetes RuntimeClass on Engine pods
- Added a 15-minute Time-to-Live (TTL) to the model download pod, configurable via `ttlSecondsAfterFinished`
  - This helps to fix an issue where a lock is held on the PersistentVolume resource, when attempting to delete the Deepgram Kubernetes namespace
- Added `engine.resources.gpuResourceName` to make the GPU resource name configurable for MIG support

### Changed

- Updated default container tags to April 2026 release (`release-260416`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-april-2026-release-260416) for additional details.

### Fixed

- Standardized sample values files to fix drift from the reference configuration (missing resource limits, null `features:` overrides, inconsistent global section, incorrect model list format)

## [0.33.0] - 2026-04-02

### Changed

- Updated default container tags to April 2026 release (`release-260402`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-april-2026-release-260402) for additional details.

## [0.32.0] - 2026-03-19

### Added

- Added `billing.server.certificatesPort` to expose the `/v1/certificates` endpoint on the Billing container

### Changed

- Updated default container tags to March 2026 release (`release-260319`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-march-2026-release-260319) for additional details.

## [0.31.0] - 2026-03-05

### Changed

- Updated default container tags to March 2026 release (`release-260305`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-march-2026-release-260305) for additional details.
- Removed the `[half_precision]` section from `engine.toml` files
  - Deepgram sets this automatically and does not require customers to manually configure it

## [0.30.0] - 2026-02-12

### Added

- Added `extraEnv` support to API, Engine, License Proxy, and Billing containers for passing custom environment variables via values.yaml.

### Changed

- Updated default container tags to February 2026 release (`release-260212`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-february-2026-release-260212) for additional details.

## [0.29.1] - 2026-02-02

### Changed

- Updated the default value for `flux.max_streams` to be a placeholder value of `0`. This parameter must be set for production workloads based on the GPU type used in the deployment.

## [0.29.0] - 2026-01-29

### Changed

- Updated default container tags to January 2026 release (`release-260129`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-january-2026-release-260129) for additional details.

## [0.28.0] - 2026-01-27

### Added

- Added Flux `max_streams` setting to Engine configuration

## [0.27.1] - 2026-01-21

### Added

- Added Billing container support for airgapped deployments

## [0.27.0] - 2026-01-15

### Added

- Added `engine.health.gpuRequired` to indicate whether GPU availability is required to be considered healthy. Defaults to `false`.
- Added support for Aura-2 Polyglot TTS (Dutch, German, French, Italian, Japanese)

### Changed

- Updated default container tags to January 2026 release (`release-260115`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-january-2026-release-260115) for additional details. The changelog describes the details of a TTS breaking change for which we recommend using a blue-green deployment strategy.

## [0.26.0] - 2025-12-29

### Changed

- Updated default container tags to December 2025 release (`release-251229`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-december-2025-release-251229) for additional details.

## [0.25.0] - 2025-12-10

### Added

- Added an optional `engine.lifecycle.postStart.command` hook to run custom commands after Engine container startup.

### Changed

- Updated default container tags to December 2025 release (`release-251210`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-december-2025-release-251210) for additional details.

## [0.24.0] - 2025-11-18

### Added

- Added `use_v2_language_detection` feature flag to support 36-language detection (disabled by default).
- Added optional EFS StorageClass creation with `engine.modelManager.volumes.aws.efs.storageClass.create` flag to support restricted environments where StorageClass creation is not permitted.

### Changed

- Updated default container tags to November 2025 release (`release-251118`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-november-2025-release-251118) for additional details.
- Updated `/v1/status` endpoint to raise four statuses: Initializing, Ready, Healthy, and Critical. See [status endpoint documentation](https://developers.deepgram.com/docs/self-hosted-status-endpoint) for details.

## [0.23.1] - 2025-11-04

### Fixed

- Quoted Voice Agent LLM model names to fix periods breaking the TOML parser

## [0.23.0] - 2025-10-29

### Changed

- Updated default container tags to October 2025 release (`release-251029`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-october-2025-release-251029) for additional details.
- Updated sample cluster configuration files to use Kubernetes 1.33 (previously 1.30)
- Updated Helm chart dependencies: cluster-autoscaler 9.52.1 (previously 9.46.3), prometheus-adapter 4.14.2 (previously 4.13.0)

### Fixed

- Fixed API templates to use correct `additionalLabels` reference
- Fixed hard coded labels and selectors

## [0.22.0] - 2025-10-15

### Added

- Added Google as a 3rd party provider for Voice Agent helm chart
- Added `topologySpreadConstraints`, which allows even distribution of pods from the same deployment across availability zones, among other criteria
- Added `redactUsage` under api features which enables redaction of usage metadata

### Changed

- Updated default container tags to October 2025 release (`release-251015`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-october-2025-release-251015) for additional details.
- Set `entity_redaction` to `true` by default, so redaction is automatically enabled if a valid NER model is available

## [0.21.0] - 2025-09-29

### Changed

- Updated default container tags to September 2025 release (`release-250929`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-september-2025-release-250929) for additional details.

## [0.20.0] - 2025-09-17

### Added

- Exposed the ability to add custom TOML sections in api.toml and engine.toml via `customToml`
- Added `nodeSelector` support for all components (API, Engine, License Proxy) to allow scheduling pods on specific nodes.
- Added configurable service types for API, Engine, and License Proxy services with ClusterIP as the default
- Added support for service annotations when using LoadBalancer service type
- Added `loadBalancerSourceRanges` configuration for LoadBalancer services to restrict access to specific IP CIDR ranges
- Added `externalTrafficPolicy` configuration for LoadBalancer services to control traffic routing behavior
- Updated sample configurations to demonstrate service configuration options including LoadBalancer security settings
- Container-level security context support to Helm templates
- Supported removing resource limits on Engine pods

### Changed

- Changed default service type from NodePort to ClusterIP for all services (API external, Engine metrics, License Proxy status)
- Updated service templates to support configurable service types and annotations

## [0.19.0] - 2025-09-12

### Added

- Changes the defaults of `.Values.api.features.formatEntityTags` and `.Values.engine.features.streamingNer` to `true`, so that NER formatting is enabled by default. This formatting is required with Nova-3 models. See our [self-hosted NER guide](https://deepgram.gitbook.io/help-center/self-hosted/how-can-i-enable-ner-formatting-in-my-self-hosted-deployment) for further details.
- Updated default container tags to September 2025 release (`release-250912`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-september-2025-release-250912) for additional details.

## [0.18.1] - 2025-09-03

### Added

- Defined `allowNonpublicEndpoints` Voice Agent flag for use with custom LLM endpoints

### Fixed

- Fixed HPA replica conflicts in API and Engine deployments by conditionally removing hardcoded replicas when autoscaling is enabled

## [0.18.0] - 2025-08-28

### Added

- Added built-in support for Voice Agent.
- Updated default container tags to August 2025 release (`release-250828`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-august-2025-release-250828) for additional details.

### Fixed

- Fixed securityContext template references for API and Engine deployments
- Fixed securityContext documentation comments

## [0.17.0] - 2025-08-14

### Added

- Updated default container tags to August 2025 release (`release-250814`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog/self-hosted-changelog#deepgram-self-hosted-august-2025-release-250814) for additional details.

## [0.16.0] - 2025-07-31

### Added

- Updated default container tags to July 2025 release (`release-250731`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog#deepgram-self-hosted-july-2025-release-250731) for additional details.

## [0.15.0] - 2025-07-10

### Added

- Apply additional annotations to the template section of Deployment resources.
- Updated default container tags to July 2025 release (`release-250710`). Refer to the [main Deepgram changelog](https://developers.deepgram.com/changelog#deepgram-self-hosted-july-2025-release-250710) for additional details.

## [0.14.0] - 2025-06-26

### Added

- Updated default container tags to June 2025 release (`release-250626`). Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-june-2025-release-250626) for additional details.

## [0.13.0] - 2025-06-10

### Added

- Updated default container tags to June 2025 release. Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-june-2025-release-250610) for additional details.

## [0.12.0] - 2025-03-31

### Added

- Updated default container tags to March 2025 release. Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-march-2025-release-250331) for additional details.

## [0.11.1] - 2025-03-28

### Added

- Exposed configuration values to enable named-entity recognition models. See the [March 2025 Deepgram Self-Hosted Changelog](https://deepgram.com/changelog/deepgram-self-hosted-march-2025-release-250307) for more details on features powered by these models.

## [0.11.0] - 2025-03-07

### Added

- Updated default container tags to March 2025 release. Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-march-2025-release-250307) for additional details.

## [0.10.0] - 2025-01-30

### Added

- Updated default container tags to January 2025 release. Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-january-2025-release-250130) for additional details.

## [0.9.0] - 2024-12-26

### Added

- Updated default container tags to December 2024 release. Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-december-2024-release-241226) for additional details.

## [0.8.1] - 2024-12-17

### Changed

- Fixed default ratio metrics in Prometheus Adapter chart values to use 0.0 to 1.0 scale to match autoscaling documentation

## [0.8.0] - 2024-11-21

### Added

- Updated default container tags to November 2024 release. Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-november-2024-release-241121) for additional details.

### Fixed

- Add the Engine Deployment tolerations to the Engine's model download Job.

## [0.7.0] - 2024-10-24

### Added

- Updated default container tags to October 2024 release. Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-october-2024-release-241024) for additional details. Highlights include:
  - Adds new [streaming websocket TTS](https://deepgram.com/changelog/websocket-text-to-speech-api)! This is a software feature, so no new TTS models are required.

### Changed

- AWS samples updated to take advantage of new [EKS accelerated AMIs](https://aws.amazon.com/about-aws/whats-new/2024/10/amazon-eks-nvidia-aws-neuron-instance-types-al2023/), which bundle the required NVIDIA driver and toolkit instead of being installed by the NVIDIA GPU operator 

## [0.6.0] - 2024-09-27

### Added

- Updated default container tags to September 2024 release. Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-september-2024-release-240927) for additional details. Highlights include:
  - Adds broader support in Engine container for model auto-loading during runtime.
    - Filesystems that don't support `inotify`, such as `nfs`/`csi` PersistentVolumes in Kubernetes, can now load and unload models during runtime without requiring a Pod restart.
- Automatic model management on AWS now supports model removal. See the `engine.modelManager.models.remove` section in the `values.yaml` file for details.
- Container orchestrator environment variable added to improve support.

### Changed

- Automatic model downloads on AWS are moved from `engine.modelManager.models.links` to `engine.modelManager.models.add`. The old `links` field is still supported, but migration is recommended.

### Fixed

- Update sample files to fix an issue with sample command for Kubernetes Secret creation storing Quay credential
  - Previous command used `--from-file` with the user's Docker configuration file. Some local secret managers, like
    Apple Keychain, scrub this file for sensitive information, which would result in an empty secret being created.

## [0.5.0] - 2024-08-27

### Added

- Updated default container tags to August 2024 release. Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-august-2024-release-240827) for additional details. Highlights include:
  - GA support for entity detection for pre-recorded English audio
  - GA support for improved redaction for pre-recorded English audio

### Fixed

- Fixed a misleading comment in the `03-basic-setup-onprem.yaml` sample file that wrongly suggested `engine.modelManager.volumes.customVolumeClaim.name` should be a `PersistentVolume` instead of a `PersistentVolumeClaim`

### Changed

- Deepgram's core products are available to host both on-premises and in the cloud. Official resources have been updated to refer to a ["self-hosted" product offering](https://deepgram.com/self-hosted), instead of an "onprem" product offering, to align the product name with industry naming standards. The Deepgram Quay image repository names have been updated to reflect this.

## [0.4.0] - 2024-07-25

### Added

- Introduced entity detection feature flag for API containers (`false` by default).
- Updated default container tags to July 2024 release. Refer to the [main Deepgram changelog](https://deepgram.com/changelog/deepgram-self-hosted-july-2024-release-240725) for additional details. Highlights include:
  - Support for Deepgram's new English/Spanish multilingual code-switching model
  - Beta support for entity detection for pre-recorded English audio
  - Beta support for improved redaction for pre-recorded English audio
  - Beta support for improved entity formatting for streaming English audio

### Removed

- Removed some items nested under `api.features` and `engine.features` sections in favor of opinionated defaults.

## [0.3.0] - 2024-07-18

### Added

- Allow specifying custom annotations for deployments.

## [0.2.3] - 2024-07-15

### Added

- Sample `values.yaml` file for on-premises/self-managed Kubernetes clusters.

### Fixed

- Resolves a mismatch between PVC and SC prefix naming convention.
- Resolves error when specifying custom service account names.

### Changed

- Make `imagePullSecrets` optional.

## [0.2.2-beta] - 2024-06-27

### Added

- Adds more verbose logging for audio content length.
- Keeps our software up-to-date.
- See the [changelog](https://deepgram.com/changelog/deepgram-on-premises-june-2024-release-240627) associated with this routine monthly release.

## [0.2.1-beta] - 2024-06-24

### Added

- Restart Deepgram containers automatically when underlying ConfigMaps have been modified.

## [0.2.0-beta] - 2024-06-20

### Added
- Support for managing node autoscaling with [cluster-autoscaler](https://github.com/kubernetes/autoscaler).
- Support for pod autoscaling of Deepgram components.
- Support for keeping the upstream Deepgram License server as a backup even when the License Proxy is deployed. See `licenseProxy.keepUpstreamServerAsBackup` for details.

### Changed

- Initial installation replica count values moved from `scaling.static.{api,engine}.replicas` to `scaling.replicas.{api,engine}`.
- License Proxy is no longer manually scaled. Instead, scaling can be indirectly controlled via `licenseProxy.{enabled,deploySecondReplica}`.
- Labels for Deepgram dedicated nodes in the sample `cluster-config.yaml` for AWS, and the `nodeAffinity` sections of the sample `values.yaml` files. The key has been renamed from `deepgram/nodeType` to `k8s.deepgram.com/node-type`, and the values are no longer prepended with `deepgram`.
- AWS EFS model download job hook delete policy changed to `before-hook-creation`.
- Concurrency limit moved from API (`api.concurrencyLimit.activeRequests`) to Engine level (`engine.concurrencyLimit.activeRequests`).

## [0.1.1-alpha] - 2024-06-03

### Added

- Various documentation improvements

## [0.1.0-alpha] - 2024-05-31

### Added

- Initial implementation of the Helm chart.

[unreleased]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.51.0...HEAD
[0.51.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.50.0...deepgram-self-hosted-0.51.0
[0.50.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.49.0...deepgram-self-hosted-0.50.0
[0.49.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.48.0...deepgram-self-hosted-0.49.0
[0.48.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.47.0...deepgram-self-hosted-0.48.0
[0.47.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.46.0...deepgram-self-hosted-0.47.0
[0.46.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.45.0...deepgram-self-hosted-0.46.0
[0.45.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.44.0...deepgram-self-hosted-0.45.0
[0.44.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.43.0...deepgram-self-hosted-0.44.0
[0.43.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.42.0...deepgram-self-hosted-0.43.0
[0.42.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.41.1...deepgram-self-hosted-0.42.0
[0.41.1]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.41.0...deepgram-self-hosted-0.41.1
[0.41.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.40.2...deepgram-self-hosted-0.41.0
[0.40.2]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.40.1...deepgram-self-hosted-0.40.2
[0.40.1]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.40.0...deepgram-self-hosted-0.40.1
[0.40.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.39.0...deepgram-self-hosted-0.40.0
[0.39.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.38.0...deepgram-self-hosted-0.39.0
[0.38.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.37.0...deepgram-self-hosted-0.38.0
[0.37.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.36.0...deepgram-self-hosted-0.37.0
[0.36.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.35.1...deepgram-self-hosted-0.36.0
[0.35.1]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.35.0...deepgram-self-hosted-0.35.1
[0.35.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.34.0...deepgram-self-hosted-0.35.0
[0.34.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.33.0...deepgram-self-hosted-0.34.0
[0.33.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.32.0...deepgram-self-hosted-0.33.0
[0.32.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.31.0...deepgram-self-hosted-0.32.0
[0.31.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.30.0...deepgram-self-hosted-0.31.0
[0.30.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.29.1...deepgram-self-hosted-0.30.0
[0.29.1]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.29.0...deepgram-self-hosted-0.29.1
[0.29.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.28.0...deepgram-self-hosted-0.29.0
[0.28.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.27.1...deepgram-self-hosted-0.28.0
[0.27.1]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.27.0...deepgram-self-hosted-0.27.1
[0.27.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.26.0...deepgram-self-hosted-0.27.0
[0.26.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.25.0...deepgram-self-hosted-0.26.0
[0.25.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.24.0...deepgram-self-hosted-0.25.0
[0.24.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.23.1...deepgram-self-hosted-0.24.0
[0.23.1]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.23.0...deepgram-self-hosted-0.23.1
[0.23.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.22.0...deepgram-self-hosted-0.23.0
[0.22.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.21.0...deepgram-self-hosted-0.22.0
[0.21.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.20.0...deepgram-self-hosted-0.21.0
[0.20.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.19.0...deepgram-self-hosted-0.20.0
[0.19.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.18.1...deepgram-self-hosted-0.19.0
[0.18.1]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.18.0...deepgram-self-hosted-0.18.1
[0.18.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.17.0...deepgram-self-hosted-0.18.0
[0.17.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.16.0...deepgram-self-hosted-0.17.0
[0.16.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.15.0...deepgram-self-hosted-0.16.0
[0.15.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.14.0...deepgram-self-hosted-0.15.0
[0.14.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.13.0...deepgram-self-hosted-0.14.0
[0.13.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.12.0...deepgram-self-hosted-0.13.0
[0.12.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.11.1...deepgram-self-hosted-0.12.0
[0.11.1]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.11.0...deepgram-self-hosted-0.11.1
[0.11.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.10.0...deepgram-self-hosted-0.11.0
[0.10.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.9.0...deepgram-self-hosted-0.10.0
[0.9.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.8.1...deepgram-self-hosted-0.9.0
[0.8.1]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.8.0...deepgram-self-hosted-0.8.1
[0.8.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.7.0...deepgram-self-hosted-0.8.0
[0.7.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.6.0...deepgram-self-hosted-0.7.0
[0.6.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.5.0...deepgram-self-hosted-0.6.0
[0.5.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.4.0...deepgram-self-hosted-0.5.0
[0.4.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.3.0...deepgram-self-hosted-0.4.0
[0.3.0]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.2.3...deepgram-self-hosted-0.3.0
[0.2.3]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.2.2-beta...deepgram-self-hosted-0.2.3
[0.2.2-beta]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.2.1-beta...deepgram-self-hosted-0.2.2-beta
[0.2.1-beta]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.2.0-beta...deepgram-self-hosted-0.2.1-beta
[0.2.0-beta]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.1.1-alpha...deepgram-self-hosted-0.2.0-beta
[0.1.1-alpha]: https://github.com/deepgram/self-hosted-resources/compare/deepgram-self-hosted-0.1.0-alpha...deepgram-self-hosted-0.1.1-alpha
[0.1.0-alpha]: https://github.com/deepgram/self-hosted-resources/releases/tag/deepgram-self-hosted-0.1.0-alpha
