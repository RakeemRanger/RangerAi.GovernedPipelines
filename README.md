# RangerAi.GovernedPipelines

Reusable Azure DevOps YAML templates for governed ARM builds and release previews.

## Layout

```text
v2/
	rai-arm-governed-build-official.yml
	rai-arm-governed-build-unofficial.yml
	rai-arm-governed-release-official.yml
	rai-arm-governed-release-unofficial.yml
	rai-arm-governed-release-whatif.yml
.pipelines/test/build/
.pipelines/test/release/
```

Templates use the `v2/` directory. Do not add new templates under `v1/`.

## Build Flow

Build callers extend the official or unofficial build template and pass their build jobs through `buildStages`. The templates download the current run's artifacts, generate an SPDX SBOM, run Microsoft Security DevOps artifact and IaC checks, and publish the SBOM and SARIF evidence with `drop_`-prefixed artifact names.

The official build additionally uses the `rai-ccf-arm-dev` workload-identity service connection to sign Authenticode-supported files when present. ARM JSON is not a SignTool-supported file format, so it is published separately as `drop_official-arm-template`; the unofficial ARM artifact is `drop_arm-template`. The official build requires the Artifact Signing Certificate Profile Signer role for supported files.

GitHub Secret Scanning and Push Protection are enabled on this GitHub repository. The retired Gitleaks Azure DevOps extension is not used in the templates.

## Release Flow

Official and unofficial release templates share `rai-arm-governed-release-whatif.yml`. The official preview consumes `drop_official-arm-template`; the unofficial preview consumes `drop_arm-template`. Both require the SBOM and CodeAnalysisLogs SARIF artifacts, validate those inputs, run `az deployment sub what-if`, and report the status and change summary. They do not run `az deployment sub create`.

The release callers under `.pipelines/test/release/` reference build pipelines in the `RangerAi.GovernedPipelines\test\build` folder and select the `main` branch. Keep these resource names aligned with the registered Azure DevOps pipeline names. Test build and release definitions are manual (`trigger: none`); run a build successfully before its release preview so the expected artifacts exist.

## Azure Setup

- Azure service connection: `rai-ccf-arm-dev`, authenticated with workload identity federation.
- Subscription deployment location: `eastus` by default; override the release template's `location` parameter when needed.
- What-if requires read access to the target subscription and resources. A future deployment stage using `az deployment sub create` will also need write permissions and should have an approval check before it runs.
- Artifact Signing uses the East US account `rai-ccf-artifact-sign` and profile `rai-ccf-arti-sign`; the service principal needs `Artifact Signing Certificate Profile Signer` on that profile.

## Run Tests

Register the YAML files in `.pipelines/test/build/` and `.pipelines/test/release/` as Azure DevOps pipelines in the `RAI` project. The build test emits a minimal ARM fixture; it does not provision Azure resources. The release test validates the resulting artifacts and previews their deployment only.
