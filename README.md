# RangerAi.GovernedPipelines

Reusable Azure DevOps YAML templates for governed ARM builds and release previews.

## Layout

```text
v2/
	rai-arm-governed-pipeline.yml
	build/
		rai-arm-governed-build-official.yml
		rai-arm-governed-build-unofficial.yml
	release/
		rai-arm-governed-release-official.yml
		rai-arm-governed-release-unofficial.yml
		rai-arm-governed-release-whatif.yml
.pipelines/test/build/
.pipelines/test/release/
```

All pipeline callers extend `v2/rai-arm-governed-pipeline.yml`. It dispatches to the official/unofficial build or release templates under `v2/build/` and `v2/release/`. Do not add new templates under `v1/`.

## Build Flow

Build callers extend the official or unofficial build template and pass their build jobs through `buildStages`. The templates download the current run's artifacts, generate an SPDX SBOM, run Microsoft Security DevOps artifact and IaC checks, and publish the SBOM and SARIF evidence with `drop_`-prefixed artifact names.

The official build additionally uses the `rai-ccf-arm-dev` workload-identity service connection to sign Authenticode-supported files when present. ARM JSON is not a SignTool-supported file format, so it is published separately as `drop_official-arm-template`; the unofficial ARM artifact is `drop_arm-template`. The official build requires the Artifact Signing Certificate Profile Signer role for supported files.

GitHub Secret Scanning and Push Protection are enabled on this GitHub repository. The retired Gitleaks Azure DevOps extension is not used in the templates.

## Release Flow

Official and unofficial release templates share `rai-arm-governed-release-whatif.yml`. The official release consumes `drop_official-arm-template`; the unofficial release defaults to `drop_arm-template`. Both validate the ARM template, SBOM, and SARIF evidence, then run ARM what-if. After a successful preview, a separate approval-gated stage resolves the inputs again, reruns what-if, and deploys at resource-group or subscription scope.

The release callers under `.pipelines/test/release/` reference build pipelines in the `RangerAi.GovernedPipelines\test\build` folder and select the `main` branch. Keep these resource names aligned with the registered Azure DevOps pipeline names. Test build and release definitions are manual (`trigger: none`); run a build successfully before its release preview so the expected artifacts exist.

Official and unofficial callers can specify `armArtifactName`, `settingsEnvironment`, and optional `reconcileSteps`. With an environment selected, the caller must declare a `RaiSettings` repository resource. The release checks out `self` and `RaiSettings` and runs the caller's reconcile steps in both the preview and deployment stages. These steps execute inside `rai-arm-release` approval-gated deployment jobs; use them only to resolve parameters and prepare deployment context, not to deploy ARM resources.

For resource-group-scoped deployments, reconcile steps set `ResolvedResourceGroupName` and `ArmParametersPath` (and optionally `ResolvedDeploymentLocation`). The shared template then runs `az deployment group what-if` with the resolved parameters. If settings opt in to resource-group creation, a reconcile step can run idempotent `az group create` after approval and before what-if. The governed template remains what-if-only. Callers without `settingsEnvironment` retain subscription-scoped what-if.

## Azure Setup

- Azure service connection: `rai-ccf-arm-dev`, authenticated with workload identity federation.
- Subscription deployment location: `eastus` by default; override the release template's `location` parameter when needed.
- What-if requires read access to the target subscription and resources. A future deployment stage using `az deployment sub create` will also need write permissions and should have an approval check before it runs.
- Artifact Signing uses the East US account `rai-ccf-artifact-sign` and profile `rai-ccf-arti-sign`; the service principal needs `Artifact Signing Certificate Profile Signer` on that profile.

## Run Tests

Register the YAML files in `.pipelines/test/build/` and `.pipelines/test/release/` as Azure DevOps pipelines in the `RAI` project. The build test emits a minimal ARM fixture; it does not provision Azure resources. The release test validates the resulting artifacts and previews their deployment only.

## Enforce Template Use

All pipeline callers must `extends` the shared entrypoint `v2/rai-arm-governed-pipeline.yml` and select a valid `pipelineKind`. To enforce this in Azure DevOps, configure an **Approvals and checks > Required template** check on the GitHub service connection used by the pipelines (`github.com_RakeemRanger (1)`). Set repository type to GitHub, repository to `RakeemRanger/RangerAi.GovernedPipelines`, ref to `refs/heads/main`, and template path to `v2/rai-arm-governed-pipeline.yml`.

The `ExtendsCheck` currently visible in the project is attached to the other GitHub connection (`github.com_RakeemRanger`), not the connection used by these pipelines. Move or recreate it on `github.com_RakeemRanger (1)` after the shared entrypoint has been merged to `main`; otherwise runs can fail while the required template is not yet available on that ref.

## Review and Release Approval

`.github/CODEOWNERS` assigns all repository files to `@RakeemRanger`. To make that review mandatory on `main`, enable branch protection with pull requests required, one approving review, and **Require review from Code Owners**. GitHub does not allow an author to approve their own pull request; have another authorized account review your own changes or use an administrator bypass if enabled.

ADO release approvals are separate from GitHub reviews. The preview and deployment stages each use the `rai-arm-release` environment, which requires one approval from the `Ranger AI Release Approvers` project group. Build jobs do not use that environment. Add future release approvers to the ADO group rather than editing the pipeline.
