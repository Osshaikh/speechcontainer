# Changelog

All notable changes to the `speech-container` Helm chart are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.3] - 2026-12-08

### Changed
- **HPA CPU target lowered to `60%`** (was `75%`) in `values.yaml` and all four example files (`stt-hi.yaml`, `stt-other.yaml`, `tts-hi.yaml`, `tts-other.yaml`) so scale-up triggers earlier before STT decoders or TTS CPU saturate during model-load time.
- Chart README, root README, overlay examples, and CI lint checks updated for `1.5.3`.

## [1.5.2] - 2026-12-08

### Changed
- **HPA scale-up behavior (`templates/hpa.yaml`):** `scaleUp.stabilizationWindowSeconds` is now `0` (was `60`) with `selectPolicy: Max` and policies `+6 Pods` or `+100%` per `30s` (was `+2 Pods` per `60s`), so sudden call bursts scale out quickly instead of waiting several minutes. `scaleDown` stays conservative (`stabilizationWindowSeconds: 300`, `selectPolicy: Min`, `1 Pod` per `120s`) to prevent thrashing.
- Chart README, root README, overlay examples, and CI lint checks updated for `1.5.2` and the new HPA behavior.

## [1.5.1] - 2026-10-26

Documentation only; no template or values changes.

### Changed
- README "Adding more languages" reordered for non-Hindi languages: the install example comes first (Marathi STT/TTS commands, a table of what each flag means, and the tags already verified on MCR), followed by a new **"Find the image for any other language"** section.
- "Find the image for any other language": links to the MCR tag pages for STT and TTS (browse and search by locale) and the JSON tag lists, which list every language available as a container; counts as of 2026-10-26 (STT 135 locales, TTS 171 voices across 60 locales, with the Indian locales); image repository and tag formats; a worked example (Malayalam) from an MCR tag to `--set image.tag` / `gatewayApi.path`; how to derive the SSML voice name from a TTS tag; which tags to skip (`-preview`, `-ubuntu`).

## [1.5.0] - 2026-10-21

Hindi and non-Hindi languages now have separate example files, and a non-Hindi release must name its language explicitly.

### Added
- **`examples/stt-other.yaml`** and **`examples/tts-other.yaml`**: shared base files for every non-Hindi STT language and TTS voice (resources, decoders, replicas, drain, PDB, required affinity to the `stt-other` / `tts-other` pools). They set no language: `image.tag` and, with a route, `gatewayApi.path` are **required** at install time. The file headers list tags and paths for English, Marathi, Gujarati, Tamil, Telugu and Bengali.
- **`image.tag` is required**: an empty tag fails with `image.tag is required: pass this language's STT image, --set image.tag=<version>-amd64-<locale> (e.g. 5.3.0-amd64-mr-in) ...` (or the voice-image wording for TTS).
- **STT/TTS image guard**: for MCR-style tags (`<version>-amd64-...`), an STT release with a voice tag (ending in `neural`), or a TTS release with an STT tag, fails with a message naming the right base file. Custom tags (for example `latest`) aren't checked.
- Clearer `gatewayApi.path` / `ingress.path` errors with a language example.
- `NOTES.txt` prints the route as `<host><path>/ via Gateway <name>` with the scheme per listener (it printed `https://` even on the internal HTTP Gateway), and uses plain ASCII so Windows `cmd` doesn't show a garbled dash.
- Validated live on AKS (`aks-bfl-speech`): Marathi STT and TTS from `stt-other.yaml` / `tts-other.yaml` behind `gateway-internal.yaml` (private IP, HTTP 80): routes accepted, `/ready` 200 through the Gateway, TTS to STT round trip recognized.
- CI renders `stt-other` / `tts-other` with a language, and checks the new failures (missing tag, swapped STT/TTS tag, route without path).

### Removed
- `examples/stt-en.yaml`, `tts-en.yaml`, `stt-ta.yaml`, `tts-ta.yaml`. English and Tamil install from `stt-other.yaml` / `tts-other.yaml` with their tag and path (README "Install a non-Hindi language").

### Changed
- `values.schema.json` allows an empty `image.tag`, so the chart's own message is shown instead of a generic schema error. The chart default (`5.4.0-amd64-en-us`) is unchanged.
- README: "What you deploy", Step 4 (non-Hindi block with English), "Install a non-Hindi language" (tag/path/voice table, Marathi commands, the checks), Appendix D uses the `-other` files, troubleshooting rows for the new errors; root README quick start installs Hindi plus a Marathi example.

### Upgrade notes
- Replace `-f examples/stt-en.yaml` with `-f examples/stt-other.yaml --set image.tag=5.4.0-amd64-en-us --set gatewayApi.path=/stt/en-US` (TTS: `tts-other.yaml`, `4.9.0-amd64-en-us-avaneural`, `/tts/en-US`; Tamil: `5.3.0-amd64-ta-in` / `4.9.0-amd64-ta-in-pallavineural`, `/stt/ta-IN` / `/tts/ta-IN`). Existing releases keep running; the change only matters on the next `helm upgrade`.
- Releases installed with a mismatched image (STT tag on a TTS release, or the reverse) now fail on upgrade; fix the tag or the base file.

## [1.4.4] - 2026-10-16

### Added
- **`examples/gateway-internal.yaml`**: shared Gateway with a private IP (internal Azure load balancer) and a plain HTTP listener on port 80, no TLS. Optional annotations for a fixed private IP or subnet.

### Changed
- `examples/gateway.yaml` renamed to **`examples/gateway-public.yaml`** (public IP, HTTPS on port 443, TLS Secret `speech-tls`); content unchanged apart from comments.
- `examples/values-gateway-route.yaml` no longer pins the listener (`gatewayApi.parentRef.sectionName` is empty), so the route attaches to the `https` listener of the public Gateway or the `http` listener of the internal one, with the same Helm command.
- README Step 3 offers both Gateways (table of IP, protocol, requirements and client URLs) and sets the hostname by editing the file; Step 6 and "Calling the containers" cover `http://` / `ws://` for the internal Gateway; troubleshooting row for an internal Gateway that gets a public IP.
- CI checks both Gateway manifests (name, no namespace, HTTPS vs HTTP, internal annotation).

### Upgrade notes
- Scripts using `examples/gateway.yaml` must switch to `examples/gateway-public.yaml` (or `gateway-internal.yaml`).
- Existing releases installed with `sectionName: https` keep working; on upgrade with the new route file the route attaches to every listener of `speech-gateway` that accepts the hostname. If your Gateway has both an HTTP and an HTTPS listener and you want HTTPS only, add `--set gatewayApi.parentRef.sectionName=https`.

## [1.4.3] - 2026-10-15

### Changed
- README deploy path installs **Hindi STT and Hindi TTS** with one explicit `helm upgrade --install` command each (image, node pool and route listed), instead of a four-release loop. English is a one-line note (same command with `stt-en.yaml` / `tts-en.yaml`). Steps 5-7 (checks, tests through the Gateway, TTS warm-up), the Key Vault loops and uninstall now cover the Hindi releases.

## [1.4.2] - 2026-10-15

Fixes from a second review of the README deploy path (AKS ready, four containers behind Gateway API).

### Changed
- **Example files renamed** so the Helm values file and the Kubernetes manifest can't be confused: `examples/approuting-gateway.yaml` → `examples/values-gateway-route.yaml` (Helm `-f`), `examples/gateway-approuting.yaml` → `examples/gateway.yaml` (`kubectl apply`).
- **Namespace follows `$NS`**: `gateway.yaml` no longer hard-codes `namespace: speech` (apply it with `kubectl apply -n $NS`), and `values-gateway-route.yaml` leaves `gatewayApi.parentRef.namespace` empty, which means the release namespace. A namespace other than `speech` now works without editing either file.
- **Examples set `nodePoolAffinity: required`**: speech pods never fall back to the system pool or another pool; when a pool is full they wait as `Pending`. Enable the cluster autoscaler on the speech pools. `--set nodePoolAffinity=preferred` restores the fallback.
- CI checks the Gateway manifest has no namespace and the route overlay's parentRef namespace is empty.

### Fixed (README)
- Step 2 split into **2a namespace (always)** and **2b credentials Secret (skipped with Key Vault)**; the Key Vault blocks no longer create the namespace. Key Vault users previously skipped the namespace and Step 3 failed with `namespaces "speech" not found`.
- The "set these once" block now derives `ENDPOINT` and `KEY` from the Speech resource and stops if either is empty, instead of creating a Secret with empty values that only fails later as `Api Key is invalid`.
- Step 7 warm-up waits for each port-forward to exit before reusing local port 15000.
- Tag lookup helper: the bash and PowerShell snippets both query STT with the same pattern (`-mr-in`), and say how to switch to TTS.
- Capacity: chart and root README both plan 2 pods per 16-core node (STT pods can burst to 8 cores); root README note on node counts clarified.
- Duplicate horizontal rule before "Production operations" removed.

### Upgrade notes
- Scripts using the old example file names must switch to `values-gateway-route.yaml` and `gateway.yaml`.
- A Gateway created from the old manifest lives in `speech`; keep installing the releases in `speech`, or re-create the Gateway in your release namespace.
- With `nodePoolAffinity: required`, pods that used to spill onto other nodes when their pool was full now stay `Pending`. Scale the pool or enable the cluster autoscaler before upgrading.

## [1.4.1] - 2026-10-15

Documentation and example fixes from a review of the 1.4.0 README for a four-language deployment (STT and TTS, Hindi and non-Hindi) behind Gateway API on AKS.

### Changed
- **Chart README restructured** around one path: prerequisites (cluster check, Speech resource, egress, hostname/TLS/DNS) → deploy in 7 steps (pull chart, namespace and Secret, Gateway, install, check, test through the Gateway, warm up TTS). Steps now run in order: the chart and example files are pulled before they're used, and every command pins `--version`.
- **Connected mode is the main text.** The containers report usage to the Speech resource every 10–15 minutes and need that egress permanently. Disconnected mode moved to Appendix A, which states that this chart doesn't support it (no license download, license or output volumes).
- **Alternatives moved to appendices**: Application Gateway for Containers, NGINX Ingress, LoadBalancer per release (B); fewer pools, custom taint key, fixed replicas (C); bulk language install (D); EKS, GKE, OpenShift, vanilla (E).
- **`gatewayApi.hostname` has no default** (was `speech.example.com`) in the chart and in `approuting-gateway.yaml` / `agc-overrides.yaml`. A forgotten hostname now fails the install (`gatewayApi.hostname or gatewayApi.hostnames is required`) instead of creating a route that answers 404. Likewise `ingress.host` has no default (was `speech.bfl.internal`) and is required when `ingress.enabled=true`.
- **Examples no longer carry a disabled `ingress:` block**; each sets only `gatewayApi.path`.
- `NOTES.txt` prints the route URL when Gateway API or Ingress is enabled.
- Chart description no longer says "disconnected".

### Added
- **`examples/gateway-approuting.yaml`**: the shared `approuting-istio` Gateway as a Kubernetes manifest (HTTPS listener `https`, TLS Secret `speech-tls`, internal load balancer option). CI checks that its name, namespace and listener match the route overlay.
- README: Speech resource creation with `--custom-domain` and a `disableLocalAuth` check; egress table limited to the billing URL host, MCR/ACR and AKS required endpoints; TLS certificate source and DNS step; tests through the Gateway (`/ready` for every language, TTS POST, STT round trip with the Speech SDK `endpoint`, 16 kHz WAV); TTS per-pod warm-up command; `--wait --timeout 20m` (30m for upgrades); Key Vault install commands combined with the Gateway overlay; uninstall removes the Gateway.
- Troubleshooting: real key-validation errors (STT `Subscription validation failed with status 'Invalid'. Api Key is invalid`; TTS `CloudKeyAccessor` / `RSACryptoServiceProvider.Decrypt` then `Aborted (core dumped)`), key authentication disabled by policy, billing endpoint unreachable, Gateway not programmed, route not accepted, 404 and certificate trust.
- CI checks every full image tag written in the chart README exists on MCR, and that installs fail without a hostname.

### Removed
- README Examples 3 and 4a/4b (4a/4b rendered without a node-pool toleration, with the surge rollout and without drain settings). A custom Secret name and keys is now one line in Step 2.
- The tag lookup helper's token request (MCR lists tags anonymously; the token endpoint returns HTML). Added a PowerShell variant.

### Fixed
- Bulk-language example works in bash 3 and zsh (no `declare -A`), uses `helm upgrade --install` with the Gateway overlay, and pins te-IN / bn-IN TTS to 4.9.0.
- The separate Quickstart (whose `kubectl port-forward` blocked the following `curl`) is replaced by the deploy steps.

### Upgrade notes
- If you relied on the old default hostnames (`speech.example.com` for Gateway API, `speech.bfl.internal` for Ingress), pass them explicitly: `--set gatewayApi.hostname=...` or `--set ingress.host=...`.
- If you enabled Ingress on top of the examples, also pass `--set ingress.path=/<stt|tts>/<locale>`: the examples no longer set `ingress.path`.

## [1.4.0] - 2026-10-15

Fixes from a deployment review of chart 1.3.0 on AKS. Review item IDs (A = incorrect, B = missing, C = docs) are in brackets. Includes the unreleased 1.3.1 STT memory change.

### Added
- **Azure Key Vault integration** [A2]. `secretProviderClass.enabled=true` now renders a `SecretProviderClass` (`secretProviderClass.create`) and mounts the Secrets Store CSI volume into the pod, so the driver syncs the billing URL and API key into the Secret named by `secretRef.name`. Supports the AKS add-on identity (`identity: addon`, default) and Workload Identity (`identity: workload`, which also adds the pod label and ServiceAccount annotation). Template fails if Key Vault is enabled without `secretRef.enabled=true`, or without vault name, tenant ID or client ID.
- **`values.schema.json`** [B9]. Unknown or mistyped keys and invalid choices now fail at install time instead of being ignored.
- **`strategy`** value: rollout strategy is configurable [A1].
- **`terminationGracePeriodSeconds`** and **`preStopSleepSeconds`** (native `preStop` sleep, Kubernetes 1.30+) for draining live calls [B3]. Template fails if the sleep isn't shorter than the grace period.
- **`startupProbe`** (`GET /ready`, up to 10 min) for model load [B6].
- **`topologySpread`** (on by default, `kubernetes.io/hostname`, `ScheduleAnyway`) and **`topologySpreadConstraints`** [B1].
- **`nodePoolAffinity`** (`preferred` | `required`) [B2].
- **`gatewayApi.hostnames`** for extra HTTPRoute hostnames [B10].
- **`examples/approuting-gateway.yaml`**: overlay for AKS app routing with Gateway API (`approuting-istio`), HTTPS listener, 3600 s timeouts [B10].
- Top-level **`imagePullSecrets`**, merged with `image.pullSecrets` [A3].
- **`nameOverride`**, **`fullnameOverride`**, **`podLabels`**, **`podAnnotations`** (documented before but not implemented).
- Lint workflow renders every example with every overlay, tests option combinations and invalid values, and checks every pinned image tag exists on MCR [A7].

### Changed (defaults)
- **Security context** [A4]: `runAsNonRoot: true`, `runAsUser`/`runAsGroup: 65532` (the images' `nonroot` user), `seccompProfile: RuntimeDefault`, `capabilities.drop: [ALL]`. Passes the Kubernetes "restricted" Pod Security Standard.
- **ServiceAccount token** no longer mounted (`serviceAccount.automountServiceAccountToken: false`) [B13].
- **Liveness probe** is a TCP check on port 5000 (`livenessProbe.type: tcpSocket`) instead of `GET /status`, which reports API key validation [B5]. `livenessProbe.type: httpGet` restores the old behaviour. Liveness and readiness `initialDelaySeconds` are now 0 because the startup probe covers model load.
- **`DECODER_MAX_COUNT`** is set only for `mode: stt` [A5]. TTS examples no longer set `concurrency`.
- **PodDisruptionBudget** on by default (`minAvailable: 1`), rendered only when the release keeps at least 2 replicas [B4].
- **`autoscaling.maxReplicas`** 6 (was 80) in chart and examples [B11].
- **`app.kubernetes.io/version`** label is taken from the image tag (for example `4.9.0` for TTS) instead of `Chart.AppVersion` [A8].
- **Image tags** [A7]: STT 5.4.0 (en-US, hi-IN; ta-IN stays on 5.3.0, the latest ta-IN tag), TTS 4.9.0 (AvaNeural, SwaraNeural, PallaviNeural). `appVersion` 5.4.0.
- **STT examples** request **8Gi** memory (was 4Gi) with an explicit **16Gi** limit [A6]. Microsoft Learn sizes STT at 4 GB plus 4-8 GB for the memory-mapped speech model.
- **Examples**: rollout `maxSurge: 0` / `maxUnavailable: 1` so upgrades finish on full dedicated pools [A1]; drain settings (STT `preStopSleepSeconds: 300`, grace 330 s; TTS 15 s / 45 s) [B3]; PDB enabled [B4]; **NGINX Ingress off** — pick a routing overlay instead [B10]; `gatewayApi.path` set per language.
- HTTPRoute and `agc-overrides.yaml` / `internal-lb.yaml` comments no longer reference the removed AGC README section or chart 1.2.7/1.3.0 [C8].

### Docs
- Chart README: Key Vault section rewritten for the implemented values (add-on and Workload Identity) [A2, C2]; new "Routing with AKS app routing (Gateway API)" section with the Gateway, internal load balancer and SDK `endpoint` usage [B10]; values tables updated (`image.pullSecrets` / `imagePullSecrets`, `replicaCount` 2, `minReplicas` 2, `maxReplicas` 6, new keys) [C1, C3, C4]; STT test uses the Speech SDK instead of `curl -X POST` (STT is WebSocket only) [C7]; TTS concurrency guidance [C5]; image tags [C6]; new "Production operations" section (drain, rollouts, HPA limits, TTS warm-up [B7], weekly TTS restart [B8], multilingual voices 24 GB and image disk/pre-pull [B12], security defaults); API key command-line exposure documented [A9].

### Upgrade notes
- **The examples no longer create an NGINX Ingress.** Add `-f examples/approuting-gateway.yaml` (or `agc-overrides.yaml`), or `--set ingress.enabled=true` to keep NGINX. Without one, `helm upgrade` deletes the existing Ingress.
- **Unknown keys now fail.** Remove misspelled or unsupported keys from your values files. The most common is `imagePullSecrets` placed under `image` (use `image.pullSecrets`, or top-level `imagePullSecrets`).
- **Non-root pods.** If you pull from a mirror that rebuilt the images with a different user, set `podSecurityContext.runAsUser`/`runAsGroup` to match, or null them. On OpenShift `restricted-v2`, null them so OpenShift assigns the UID.
- **Each STT pod reserves 4Gi more memory.** On a 16-core / 32 GB STT node, CPU requests (4 cores) still limit placement to 3 pods, which fit within 8Gi each.
- **`preStopSleepSeconds` needs Kubernetes 1.30+.** On older clusters set it to 0.
- **Pods using a `nodePool`** with `topologySpread` on and a 1-node pool still schedule (`ScheduleAnyway`), but both replicas share the node; add a second node for node-level HA.
- Upgrade with your example file plus overlay rather than `--reuse-values`, so the new defaults apply.

## [1.3.0] - 2026-10-08

### Added
- **`nodePool` value** (plus `nodePoolKey`, default `workload`). Setting one value, e.g. `nodePool: stt-hi`, makes the chart generate a toleration for `workload=stt-hi:NoSchedule` and a soft (preferred) node affinity for nodes labelled `workload=stt-hi`. Replaces the repeated toleration/affinity blocks previously copied into every example.
- `NOTES.txt` now prints the target node pool.

### Changed — examples now target a four-pool layout
- `stt-hi.yaml` → `nodePool: stt-hi`; `stt-en.yaml`, `stt-ta.yaml` → `nodePool: stt-other`.
- `tts-hi.yaml` → `nodePool: tts-hi`; `tts-en.yaml`, `tts-ta.yaml` → `nodePool: tts-other`.
- `prod-overrides.yaml` → `nodePool: speech` (single shared pool).
- Hindi gets dedicated STT and TTS pools; every other language shares one STT and one TTS pool. Placement stays soft, as before.
- Chart README §3, architecture diagram, values reference, Examples 5/6/13/14 and troubleshooting, plus root README capacity tables, updated for the four-pool layout.

### Upgrade notes
- Clusters still using the two-pool layout (`workload=stt` / `workload=tts`) must either relabel/retaint their pools to the four new values, or set `nodePool=stt` / `nodePool=tts` per release. Otherwise pods using the examples won't tolerate the existing pool taints and stay `Pending` (or fall back to other untainted nodes).
- Setting `affinity` explicitly still works and replaces the generated affinity. Entries in `tolerations` are now added to the `nodePool` toleration instead of being the only tolerations.

## [1.2.6] - 2026

### Removed — Trim README callouts per user request
- **§2 (Network whitelisting):** removed the "No inbound from the public internet" line, the ACR-mirroring 💡 callout, and the 🔒 Azure Firewall / NSG Service Tag callout.
- **§5b (AGC):** removed the introductory 💡 (Gateway API CRD bundling), 🔴 CRITICAL RBAC callout, 🟠 HIGH subnet-delegation callout, ⚠️ re-run idempotency callout, and ⚠️ "do not use 1.0.0" callout.
- The corresponding **code/commands** in §5b (three role assignments, subnet delegation step, `1.10.28` version pin, namespace pre-step, provider registration poll, `$SUBNET_ID` lookup, `--resolve` smoke test) remain in place — only the narrative callout boxes were stripped.

### Why
User request to slim down the README narrative; the working install commands stay.

## [1.2.5] - 2026

### Added — §5b hardened based on fresh end-to-end install validation
Walked through the §5b runbook from scratch on a clean AKS cluster (`iitbombay-aks`) to deploy Gujarati STT + TTS via AGC. Identified gaps that produced confusing failures (controller installs successfully but AGC never provisions; subnet "not delegated" errors; smoke-test curl always fails without DNS). All findings folded back into §5b:

**Critical fix — RBAC.** Reader role alone is insufficient. AGC provisioning silently fails with `AuthorizationFailed: Microsoft.ServiceNetworking/trafficControllers/write`. §5b now assigns three roles to the ALB Controller MI: (1) **Reader** on node RG, (2) **AppGw for Containers Configuration Manager** on node RG (so the controller can create/manage traffic controllers + associations), (3) **Network Contributor** scoped to the AGC subnet only (so the controller can create the AGC frontend NIC). Added a 🔴 CRITICAL callout above the bash block explaining the failure mode and how to spot it in logs.

**High-severity fix — Subnet delegation.** AGC requires the association subnet to be pre-delegated to `Microsoft.ServiceNetworking/trafficControllers`. The ALB Controller does NOT auto-delegate. Without delegation, the controller logs `AppGwForContainersAssociationSubnetNotDelegatedToTrafficController` and association creation loops. §5b now has an explicit step 4 (`az network vnet subnet update --delegations Microsoft.ServiceNetworking/trafficControllers`) before the ApplicationLoadBalancer CR, plus a 🟠 HIGH callout enumerating subnet requirements (/24+, empty, same VNet as AKS — no peered VNets).

**Medium-severity fix — ALB chart version.** Added explicit warning not to use ALB chart `1.0.0` (malformed `values.schema.json` makes `helm install` and `helm upgrade --reuse-values` both fail with `json-pointer ... imagePullSecret not found`). Kept `1.10.28` pin as known-good baseline with link to MCR tag list for newer releases.

**Other improvements:**
- Added step 0: `kubectl create namespace speech` (the ALB CR, TLS Secret, and Gateway all live in it).
- Added active polling for `Microsoft.ServiceNetworking` registration state (provider registration is async; previous version of §5b moved straight to helm install which could race).
- Replaced the `<subnet-id-of-an-AGC-delegated-subnet>` placeholder in the ApplicationLoadBalancer CR with `$SUBNET_ID` captured by the new step 4 lookup.
- Added a smoke-test snippet under the per-release install section that uses `--resolve $AGC_FQDN` so the curl works before DNS is set up — previously the documented `curl https://speech.example.com/...` always failed for first-time users.
- Added a note explaining why the Gujarati install commands reference `stt-en.yaml` / `tts-en.yaml` (they're locale-agnostic scheduling/resource templates; the image is overridden per-release).
- Added a "re-running after a failed install" callout reminding users to delete leftover MI / federated credential before re-running the create commands.

### Why
The §5b runbook was technically complete but didn't surface the failure modes that block ~100% of first-time AGC installs — RBAC and subnet delegation. With these fixed, the runbook now matches what a clean end-to-end install actually requires.

## [1.2.4] - 2026

### Changed — §5b trimmed to prereqs + onboarding instructions only
- **Removed "Feature parity vs nginx Ingress" comparison table** (path-prefix routing, prefix stripping, timeouts, body size, WebSocket, TLS, hostname multiplexing rows) from end of §5b.
- **Removed "Migration tip"** paragraph about running both controllers in parallel during cutover.
- **Removed "Why migrate" marketing preamble** ("ingress-nginx is in maintenance mode... AGC is Microsoft's managed, Azure-native L7 load balancer...") from start of §5b.
- §5b now contains exactly what's needed to onboard speech containers via AGC: one-time cluster setup steps (RP registration, MI + federated cred, ALB Controller helm install, ApplicationLoadBalancer CR, TLS Secret options, Gateway resource) followed by per-release `helm install` with `agc-overrides.yaml`. No comparative knowledge, no migration discussion.

### Why
The chart README is for operators onboarding the chart, not for evaluating ingress technologies. Comparison and migration content was clutter for the target reader (someone already committed to using AGC) and is better suited to a separate evaluation doc if needed.

## [1.2.3] - 2026

### Changed — Documentation reorganization
- **Moved "Capacity planning" section from chart README to repo root README.** The full model (per-container resource requirements, recommended node families, per-pod throughput, sizing for a target call volume, reference sizing table up to 5M calls/month, tunable assumptions) now lives in the root `README.md` as a top-level section. The chart README retains a short pointer back to it. Rationale: capacity planning is platform-neutral and one of the first things a customer/architect evaluating the chart needs — surfacing it at the repo root makes it visible to anyone landing on the GitHub project page without having to open the chart subfolder.
- **Removed Section B (Client-side SDK egress) from §2 "Network / firewall whitelisting".** The section was niche (only relevant if callers use the Speech SDK rather than raw REST) and the SDK-issued-token flow is documented thoroughly by Microsoft Learn upstream. Removing it keeps §2 focused on the mandatory container-pod egress that 100% of deployments need. The §2 anchor and TOC entry are unchanged so external links don't break.
- **Removed "two categories" preamble and "A) Container pod egress (mandatory)" subheading** from §2 since there is now only one category. Section content (FQDN table, concrete example, minimum firewall rule set, ACR mirroring callout, Azure Firewall/NSG Service Tag callout) is preserved verbatim.

### Why
Both reorganizations are part of polishing the repo for client-facing review — making the high-value sizing model discoverable at the repo root, and trimming the firewall section to only the rules every deployment actually needs.

## [1.2.2] - 2026

### Fixed — AGC §5b TLS Secret prerequisite was missing
- **Added step 6: "Create the TLS Secret that the HTTPS listener will reference"** before the Gateway creation step. The prior README referenced `certificateRefs.name: speech-tls` in the Gateway listener but never told the reader how to create that Secret, so the Gateway would silently sit at `PROGRAMMED=False` with an `InvalidCertificateRef` reason.
- **Three TLS options documented** so users can pick by environment:
  - **Option A (dev/test)** — `openssl` self-signed cert + `kubectl create secret tls` one-liner.
  - **Option B (production)** — cert-manager `Certificate` resource using a `ClusterIssuer` (Let's Encrypt or other ACME), with automatic rotation.
  - **Option C (production, Azure-native)** — Azure Key Vault cert projected via the Secrets Store CSI driver, syncing into a `kubernetes.io/tls` Secret.
- **Added TLS prerequisite reminder callout** below the Gateway block clarifying the smoke-test fallback (switch to HTTP listener, add HTTPS later as a Secret + listener change with no chart edit needed) and the DNS/SNI hostname matching requirement.
- **Renumbered subsequent step** from 6 → 7 (Gateway creation now follows TLS Secret creation).

### Why
A peer following §5b end-to-end hit `PROGRAMMED=False` on the Gateway because the `speech-tls` Secret reference had no creation instructions anywhere in the README. The fix makes §5b genuinely production-grade by spelling out cert lifecycle ownership (manual, cert-manager, or Key Vault) explicitly.

## [1.2.1] - 2026

### Fixed — AGC §5b aligned with official Microsoft Quickstart
- **Removed misleading `kubectl apply ... gateway-api/standard-install.yaml` step** from §5b "One-time cluster setup". The Microsoft `alb-controller` Helm chart bundles the Gateway API Standard channel CRDs and applies them as part of `helm install`. A separate CRD install is only required for non-AGC Gateway API implementations (Istio, Envoy Gateway, Cilium, NGINX Gateway Fabric).
- **Added the missing managed identity + federated credential setup** that the official Microsoft Quickstart requires (resource provider registration, `az extension add --name alb`, `az identity create`, Reader role on the node resource group, federated credential bound to `system:serviceaccount:azure-alb-system:alb-controller-sa`).
- **Bumped ALB Controller chart version reference** from `1.0.0` to `1.10.28` (current at time of release) with a note pointing to MCR tags for users to check the latest.
- **Added `--set albController.namespace=$CONTROLLER_NAMESPACE`** to the helm install command, matching the official documentation pattern.
- **Added an explanatory callout** clarifying *why* the Gateway API CRDs don't need a separate install step on AGC.

### Why
A peer noticed the Microsoft official quickstart doesn't include the standalone Gateway API CRD install step, and asked why our README did. The step was a leftover from a generic Gateway API install pattern and was wrong specifically for AGC on AKS — the chart itself ships the CRDs.

## [1.2.0] - 2026

### Added — Gateway API support (Application Gateway for Containers on AKS)
- **New routing mode: Gateway API `HTTPRoute`** via the `gatewayApi.*` value block in `values.yaml`. Mutually exclusive with the legacy `ingress.enabled=true` (chart fails fast at template time if both are enabled, with a clear error message).
- **New template `templates/httproute.yaml`** — renders a Gateway API v1 `HTTPRoute` attached to a pre-existing parent Gateway, with:
  - `PathPrefix` match on `gatewayApi.path` (same per-release semantics as `ingress.path`)
  - `URLRewrite` filter (`ReplacePrefixMatch: /`) to strip the language prefix before forwarding — equivalent to nginx's `rewrite-target: /$2`
  - `timeouts.request` / `timeouts.backendRequest` for long-running STT streaming sessions (Gateway API v1.1+)
  - Backend ref to the chart's existing Service on its existing port
- **New example overlay `examples/agc-overrides.yaml`** — drop-in file that flips `ingress.enabled=false` and `gatewayApi.enabled=true`. Layer on top of any `stt-*.yaml` / `tts-*.yaml` example to deploy the same language container via AGC instead of nginx.

### Added — README §5 rewritten as "Ingress controller (or Gateway API)"
- Now presents both options side-by-side with a status table (nginx is "maintenance mode" / AGC is "recommended for AKS").
- **§5a NGINX Ingress** — existing install path, unchanged.
- **§5b Application Gateway for Containers (AGC) on AKS** — new section covering:
  - Why migrate (ingress-nginx EOL, Gateway API direction)
  - 5-step one-time cluster setup: Gateway API CRDs, register `Microsoft.ServiceNetworking` provider, install ALB Controller from MCR Helm registry, create `ApplicationLoadBalancer` CR, create parent `Gateway` resource with HTTPS listener
  - Per-release install commands using `-f examples/agc-overrides.yaml`
  - Verification (`kubectl get httproute`, curl through AGC frontend)
  - **Feature parity table** showing how each nginx capability (path rewrite, timeouts, body size, WebSocket, TLS, hostname multiplexing) maps to the HTTPRoute / Gateway model
  - Migration tip: run both controllers in parallel during cutover

### Why this matters
- `ingress-nginx` was placed in maintenance mode by the Kubernetes community and will be sunset. On AKS, Microsoft's strategic replacement is Application Gateway for Containers (AGC), which speaks Gateway API natively. This release lets the chart serve both worlds without forking: existing nginx users keep working unchanged; new AKS deployments can adopt AGC by adding a single `-f agc-overrides.yaml` overlay.

## [1.1.10] - 2026

### Changed
- **§"Network / firewall whitelisting" rewritten and expanded** (Prerequisite #2). Previous table was too thin to be actionable for security/network teams. New version splits egress into two clear categories:
  - **A) Container pod egress** (mandatory) — now includes the regional Cognitive Services endpoint (`<region>.api.cognitive.microsoft.com`) alongside the resource endpoint (`<resource>.cognitiveservices.azure.com`), with explicit protocol/port columns, expanded "When required" cadence text (10–15 min for connected mode telemetry, every 7+ days for disconnected commitment renewal), and a worked example showing exactly which two FQDNs to whitelist for a sample resource.
  - **B) Client-side egress** (only if callers use the Speech SDK) — documents the regional and resource-scoped `/sts/v1.0/issueToken` endpoints the SDK calls before hitting the container. Explicitly notes that raw REST/curl callers do not need this.
- Added a "Concrete example" callout showing the exact two URLs (resource endpoint + regional endpoint) for a sample `myspeechres` / `centralindia` deployment, and pointing users to the Azure portal "Keys and Endpoint" blade as the source of truth for the resource URL.
- Added an Azure Firewall / NSG guidance callout recommending **FQDN application rules** or the `CognitiveServicesManagement` Service Tag instead of brittle IP-based allowlists (Cognitive Services FQDNs sit behind Front Door, so IPs rotate).
- Updated ACR mirror example to use 5.4.0 (current STT line) instead of stale 5.3.0.

## [1.1.9] - 2026

### Fixed (blocking for Telugu STT and any future per-locale STT drift)
- **README Example 14 bulk install: Telugu STT tag corrected** `5.3.0-amd64-te-in` → `5.4.0-amd64-te-in`. The 5.3.0 tag does not exist on MCR — `te-IN` STT jumped straight from `3.10.0` to `5.4.0`. Following Example 14 verbatim caused guaranteed `ImagePullBackOff` for Telugu STT (peer-reported and verified live on `iitbombay-aks`).
- **All STT tags in Example 14 verified against MCR Registry v2 API** and pinned to actual published versions: en/hi/te use `5.4.0`; ta/mr/bn/gu use `5.3.0`.

### Added
- **New STT version-drift warning callout** in §"Adding additional language containers" — parallel to the existing TTS callout. Documents the actual STT-version-per-locale table (5.4.0 vs 5.3.0 vs preview-only) and reminds users that STT versions are **not synchronized**. Explicitly calls out the Telugu trap (no 5.3.0-te-in tag).
- Example 14 STT block now includes inline comments pointing back to the Tag lookup helper and noting which locales sit on which version line.

### Changed
- Header comment in Example 14 reworded from "STT line is 5.3.0 for all locales" → "STT versions are NOT synchronized across locales; always re-check with the Tag lookup helper before running".
- TTS comment clarified: "4.7.0 is the universal current line for every locale Microsoft publishes" — i.e., TTS and STT have different version-synchronization behaviors.
- Example 14 TTS block extended to include `bn-IN` (`4.7.0-amd64-bn-in-tanishaaneural`) so the example demonstrates the same locale set across both workloads.

### Fixed (cosmetic)
- **Quickstart `/ready` curl comment** now shows actual JSON payload (was `→ "OK"`). Brings Quickstart in sync with the Verifying section already fixed in 1.1.7.
- **TTS `/ready` JSON example** corrected: `"service":"texttospeech"` → `"service":"neuraltexttospeechonprem"` (matches the actual container response field; observed via live curl on chart 1.1.8 deployment).

## [1.1.8] - 2026

### Fixed (blocking for multi-language adopters)
- **All TTS examples and references standardized on `4.7.0`** (previously a mix of `4.6.0` and `4.7.0`). Validated against MCR: locales `ta-IN`, `mr-IN`, `te-IN`, `bn-IN`, `gu-IN`, `kn-IN`, `ml-IN`, `pa-IN`, `ur-IN` are published **only on the 4.7.0 line** — there is no `4.6.0` tag for them. The `4.7.0` line also covers all en-US and hi-IN voices, so it's now the safe universal default. Following the previous `4.6.0` pattern caused guaranteed `ImagePullBackOff` for any non-English/Hindi locale (peer-reported failure for Marathi `mr-IN` and Tamil `ta-IN`).
- `examples/tts-en.yaml`: `4.6.0-amd64-en-us-avaneural` → `4.7.0-amd64-en-us-avaneural`.
- `examples/tts-hi.yaml`: `4.6.0-amd64-hi-in-swaraneural` → `4.7.0-amd64-hi-in-swaraneural`.
- `values.yaml` example comments updated to 4.7.0 with a note that new locales ship only on 4.7.0.

### Added
- **Tag lookup helper** in §"Adding additional language containers" — curl + jq snippet against the MCR v2 registry API to list every published tag for a locale before installing. More reliable than `docker pull` and catches typos before `ImagePullBackOff`.
- **TTS version-stream warning callout** at the top of the image naming pattern section, explicitly listing which locales require 4.7.0 and warning against copying the legacy 4.6.0 pattern for new languages.
- **Multi-language capacity callout** under Example 14 bulk-install — explains that each language = one extra pod, and that with chart defaults only 2 TTS pods fit per 16-core node. Rule of thumb: `ceil(num_TTS_languages / 2)` ttspool nodes. Explains why pods stay `Pending` instead of escaping to other pools (taint `workload=tts:NoSchedule` blocks fallback by design).
- **Example 14 (bulk install) extended** with a parallel TTS loop covering en/hi/ta/te/mr on 4.7.0, demonstrating the universal TTS line in practice.

### Changed
- Header banner reworded: `5.3.0 (STT) / 4.6.0+ (TTS — varies)` → `5.3.0 (STT) / 4.7.0 (TTS — current; some legacy en-US/hi-IN voices also on 4.6.0)` with explicit list of locales that require 4.7.0.
- Default-values reference: `4.6.0-amd64-en-us-avaneural` → `4.7.0-amd64-en-us-avaneural` (matches the updated example file).
- Capacity-planning ttspool row now explicitly states "1 node per 2 language containers" so the multi-language sizing math is visible without scrolling to the troubleshooting section.
- `appVersion` note clarifies TTS line is now 4.7.0 (legacy 4.6.0 still exists for some en/hi voices).

## [1.1.7] - 2026

### Fixed (blocking)
- `examples/tts-ta.yaml` image tag corrected from non-existent `4.6.0-amd64-ta-in-pallavineural` to actual MCR-published `4.7.0-amd64-ta-in-pallavineural` (Tamil TTS is on a newer version stream than en-US/hi-IN). The previous tag caused `ImagePullBackOff` for any client following the README literally.
- All four en/hi example values files now use `host: speech.example.com` (previously `speech.bfl.internal`, a leftover from an internal customer engagement). Now consistent with Tamil examples and README narrative.
- README Example 12 (Tamil TTS) and "Image naming pattern" table updated to reference the correct `4.7.0` tag.

### Fixed (doc consistency)
- README header now reflects current chart version (was stuck at 1.1.4).
- Clarified Prerequisite #1 — same chart works for both **Connected mode** (S0 key, no commitment plan) and **Disconnected mode** (S0 + commitment tier). Previous wording incorrectly implied commitment is always required.
- `helm pull` walkthrough now lists all 7 example files (added `stt-ta.yaml`, `tts-ta.yaml`).
- "Verifying" section: `/ready` responses now show actual JSON payload (`{"service":"...","ready":"ready","message":"Api Key is valid, no action needed."}`) instead of the misleading `"OK"`.
- "Upgrading" section: `helm repo update osshaikh` → `helm repo update speech-container` (matches the repo alias used in the install instructions).
- Troubleshooting cross-reference to Network section: anchor `#4-network--firewall-whitelisting` → `#2-network--firewall-whitelisting` (was broken).
- TOC entry "Azure Key Vault integration (AKS)" now anchors to the actual `<details>` block inside the secret section, not the duplicate `#4-speech-credentials-secret` anchor.
- README "Required versions" now explicitly states Helm 4.x is also tested and supported (previous floor of 3.10 only).

## [1.1.6] - 2026

### Added
- "Image & documentation references" subsection in the chart README — direct links to MCR tag pages for STT and TTS, Microsoft Learn how-to, language-support catalog, TTS voice gallery, and disconnected containers commitment tier docs.
- Repo front-page README now includes the same key image links inline under "Supported workloads".

### Changed
- Repo README workload table: Tamil added to validated locales (matches new `examples/*-ta.yaml`); TTS voice example updated from JennyNeural to AvaNeural to match the actual default in `examples/tts-en.yaml`.

## [1.1.5] - 2026

### Added
- `examples/stt-ta.yaml` and `examples/tts-ta.yaml` — ready-to-use Tamil STT and Tamil TTS (PallaviNeural) values, with the same toleration / affinity / resource pattern as the en-US and hi-IN examples.
- TTS synthesis verification step in the README's "Verifying the install" section (curl POST with SSML payload to `/cognitiveservices/v1`).
- README note clarifying that `appVersion` tracks the STT image line; TTS has an independent version stream.

### Changed
- Examples 11 (Tamil STT) and 12 (Tamil TTS) in the README — dropped the redundant `--set image.repository=...` override. The chart's `_helpers.tpl` auto-derives the repository from `mode`, so only `image.tag` needs overriding. Now consistent with Example 13.

## [1.1.4] - 2026

### Changed
- STT example values now request `cpu: 4, memory: 4Gi` by default (Microsoft Learn minimum for STT).
- TTS example values now request `cpu: 6, memory: 12Gi` by default (Microsoft Learn minimum for TTS).
- Limits inherit chart default (`cpu: 8, memory: 16Gi`) — only requests changed.
- Example concurrency knobs aligned to CPU requests (STT=4, TTS=6).

### Notes
- Chart-level defaults in `values.yaml` remain at `8c / 8Gi` request, `8c / 16Gi` limit (unchanged).

## [1.1.3] - 2026

### Added
- Soft `nodeAffinity` (weight 100) baked into all four example values files so pods *prefer* matching workload pool but fall back gracefully.

## [1.1.2] - 2026

### Added
- Optional `secretRef.enabled` mode — sources `billing` and `apikey` from a Kubernetes Secret instead of inline `args`.

## [1.1.1] - 2026

### Changed
- Unified STT and TTS deployment template into a single chart (was two charts in 1.0.x).

## [1.1.0] - 2026

### Added
- `Ingress` template (per-release host-based routing).
- `HorizontalPodAutoscaler` template.
- `PodDisruptionBudget` template.
- `tolerations` value for split-pool scheduling.

## [1.0.2] - 2026

### Fixed
- `args.apikey` validation — fail-fast at lint time when neither inline key nor `secretRef` is set.

## [1.0.0] - 2026

### Added
- Initial chart release: STT + TTS containers via Deployment + Service.
- Microsoft Container Registry (MCR) image references for `speech-to-text` and `neural-text-to-speech`.

[1.1.4]: https://github.com/Osshaikh/speechcontainer/releases/tag/v1.1.4
