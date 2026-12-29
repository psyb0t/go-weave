# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.4.5, 2026-12-29

- Added the `UserEmail` and `UserId` fields (`*string`, JSON `user_email` and `user_id`) to `AgentSpanSchema`.
- Updated the `Key` field comment on `AgentGroupByRef`: `user_email` and `user_id` are now listed as allowed span columns. No existing type or method changed.

## v0.4.4, 2026-12-19

- Added the `FeatureParallelToolCalling` field (`*bool`, JSON `featureParallelToolCalling`) to `LLMModelDetails`. No existing type or method changed.

## v0.4.3, 2026-12-18

- Added a doc comment to the `Key` field of `AgentGroupByRef`. It lists the span columns allowed when `source` is `field` or `column`, and says `custom_attrs_*` sources accept any user-defined key. No existing type or method changed.

## v0.4.2, 2026-12-11

- Added the `Scope` field (`*AgentConversationTagFilterScope`, JSON `scope`) to `AgentConversationTagFilter`. It matches tags on any trace in the conversation or on the queried trace.
- Added the `AgentConversationTagFilterScope` type with the constants `AgentConversationTagFilterScopeAnyTraceInConversation` and `AgentConversationTagFilterScopeTrace`, and a `Valid` method.
- Added the `InsightFilterScope` field (`*AgentSpansQueryReqInsightFilterScope`, JSON `insight_filter_scope`) to `AgentSpansQueryReq`. It matches each Insights filter on any trace in the conversation, or all filters on the queried trace.
- Added the `AgentSpansQueryReqInsightFilterScope` type with the constants `AgentSpansQueryReqInsightFilterScopeAnyTraceInConversation` and `AgentSpansQueryReqInsightFilterScopeTrace`, and a `Valid` method.
- Reworded the field comments on `AgentConversationTagFilter`. No existing type or method changed.
- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12, which fixes the `net/http` vulnerabilities GO-2026-7052, GO-2026-7051 and GO-2026-7049 found by govulncheck.
- Updated the development image to `golang:1.26.12-trixie`.

## v0.4.1, 2026-12-09

- Added the `IncludeMessagePreviews` field (`*bool`, JSON `include_message_previews`) to `AgentSpansQueryReq`.
- Added the `RootSpanId` field (`*string`, JSON `root_span_id`) to `AgentTraceChatRes`.
- Documented the `SortBy` field on `AgentSpansQueryReq`: allowed sort keys differ with and without `group_by`, and span columns are rejected for grouped queries. No existing type or method changed.

## v0.4.0, 2026-12-08

- Changed the 422 response type of four genai span endpoints from `HTTPValidationError` to a per-endpoint union type. The 422 response is either `HTTPValidationError` or an object with a `Reason` string (JSON `reason`).
- Changed the `JSON422` field and the `GetJSON422` method on `GenaiCustomAttrsSchemaAgentsSpansCustomAttrsSchemaPostResponse`, `GenaiSpansExistsAgentsSpansExistsPostResponse`, `GenaiSpansQueryAgentsSpansQueryPostResponse` and `GenaiSpansStatsAgentsSpansStatsPostResponse`. They now use `*GenaiCustomAttrsSchemaAgentsSpansCustomAttrsSchemaPost422JSONResponseBody`, `*GenaiSpansExistsAgentsSpansExistsPost422JSONResponseBody`, `*GenaiSpansQueryAgentsSpansQueryPost422JSONResponseBody` and `*GenaiSpansStatsAgentsSpansStatsPost422JSONResponseBody`. Callers that read these fields must call `AsHTTPValidationError()` on the union.
- Added the matching `...422JSONResponseBody1` types, each with a `Reason` field, for the four endpoints.

## v0.3.4, 2026-11-24

- Added the `RootOperationName` field (`*string`, JSON `root_operation_name`) to `AgentTraceChatRes`. No existing type or method changed.

## v0.3.3, 2026-11-20

- Added the `AgentConversationTagFilter` type with `TagIds` (`[]openapi_types.UUID`, JSON `tag_ids`) and `Exclude` (`*bool`, JSON `exclude`). It filters conversations by live tag assignments: include any listed tag, or drop conversations with any listed tag when `Exclude` is true.
- Added the `TagFilter` field (`*AgentConversationTagFilter`, JSON `tag_filter`) to `AgentSpansQueryReq`. No existing type or method changed.

## v0.3.2, 2026-11-19

- Added the `SortBy` field (`*[]AgentSortBy`, JSON `sort_by`) to `AgentConversationChatReq`. Only `started_at` is supported. When omitted, the endpoint still returns the most recent `limit` turns in ascending `started_at` order.
- Updated the `Offset` field comment on `AgentConversationChatReq`: it now skips turns in the requested sort order. No existing type or method changed.

## v0.3.1, 2026-11-18

- Added the `TrainingSequenceLimit` field (`*int`, JSON `trainingSequenceLimit`) to `LLMModelDetails`. No existing type or method changed.
- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859 found by govulncheck.
- Updated the development image to `golang:1.26.11-trixie`.

## v0.3.0, 2026-11-05

- Breaking: removed the `JSON200` field and the `GetJSON200` method from `ExportGenaiTraceAgentsOtelV1TracesPostResponse`. The published spec no longer declares a JSON body for the 200 response of the OTel trace export endpoint (`POST /agents/otel/v1/traces`).
- `ParseExportGenaiTraceAgentsOtelV1TracesPostResponse` no longer decodes the response body. Read the raw bytes from `Body` instead.

## v0.2.2, 2026-11-04

- Added the `GenaiSpansExistsAgentsSpansExistsPost` endpoint (`POST /agents/spans/exists`, JSON body or `GenaiSpansExistsAgentsSpansExistsPostWithBody`). It checks whether any span matches project-scoped filters.
- Added the matching `GenaiSpansExistsAgentsSpansExistsPostWithResponse` and `GenaiSpansExistsAgentsSpansExistsPostWithBodyWithResponse` methods, the request builders `NewGenaiSpansExistsAgentsSpansExistsPostRequest` and `NewGenaiSpansExistsAgentsSpansExistsPostRequestWithBody`, and the parser `ParseGenaiSpansExistsAgentsSpansExistsPostResponse`.
- Added the types `AgentSpansExistsReq` (`ProjectId`, `Query`, `StartedAfter`, `StartedBefore`), `AgentSpansExistsRes` (`Exists`), `GenaiSpansExistsAgentsSpansExistsPostJSONRequestBody` and `GenaiSpansExistsAgentsSpansExistsPostResponse`.
- The new methods are also on `ClientInterface` and `ClientWithResponsesInterface`, so code that implements these interfaces itself, such as a mock, must add them. No existing method or type changed.

## v0.2.1, 2026-11-02

- Added the project export endpoints: `ExportProjectData` (`POST /v1/entities/{entity}/projects/{project}:export`, JSON body or `ExportProjectDataWithBody`) starts an export, and `GetProjectExport` (`GET /v1/entities/{entity}/projects/{project}/exports/{export}`) reads its status.
- Added the matching `ExportProjectDataWithResponse`, `ExportProjectDataWithBodyWithResponse` and `GetProjectExportWithResponse` methods, the request builders `NewExportProjectDataRequest`, `NewExportProjectDataRequestWithBody` and `NewGetProjectExportRequest`, and the parsers `ParseExportProjectDataResponse` and `ParseGetProjectExportResponse`.
- Added the request and response types `ExportBody`, `ExportBodyTargets`, `ExportProjectDataJSONRequestBody`, `ExportProjectDataResponse`, `GetProjectExportResponse`, `ExportStartedResponse`, `ExportStatusResponse`, `ExportStatusResponseState`, `ExportErrorResponse`, `ExportAuthorizationErrorResponse`, `JobArtifact` and `JobFailure`.
- The new methods are also on `ClientInterface` and `ClientWithResponsesInterface`, so code that implements these interfaces itself, such as a mock, must add them. No existing method or type changed.

## v0.2.0, 2026-10-28

- The client is generated from the spec the W&B Weave trace server publishes at `https://trace.wandb.ai/openapi.json`. The Stainless-hosted copy of the spec it used before is no longer publicly readable, so scheduled regeneration had stopped.
- Breaking: the published spec adds 74 endpoint methods and removes the `/inference/v1/{path}` proxy operations (the `InferenceGet*` and `InferencePost*` methods). `Expr` is now `Query_Expr`, and `Operation` is split into inline union types. The v2 list endpoints for datasets, models, ops, scorers and evaluations, `/threads/stream_query` and `/annotation_queues/query` return newline-delimited JSON, so their responses no longer have a `JSON200` field.
- `scripts/patch-spec.sh` declares `application/jsonl` for `POST /calls/stream_query`, which the published spec lists as `application/json`. Without it the client would decode the stream as a single JSON value and fail on any stream longer than one line.
- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.3, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.1, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.0, 2026-10-16

- Added `weave`, a REST client generated with oapi-codegen from the OpenAPI document published with W&B's Weave Stainless SDK (W&B Weave trace server, spec version 0.1.0, OpenAPI 3.1.0). It covers all 74 paths: calls, objects, tables, files, feedback, costs, refs, threads, annotation queues, evaluations, OTel trace export, inference routing and the v2 entity/project resources (datasets, evaluations, evaluation runs, models, ops, predictions, scorers, scores).
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- The generated code is split into `types.gen.go` (models) and `client.gen.go` (client).
- `make generate` reads the current spec URL from the `.stats.yml` of wandb/weave-stainless, downloads the spec and regenerates the client. The spec is not committed.
- Added the `go-weave` agent skill: `claude plugin install go-weave@psyb0t` for Claude Code, `codex plugin add go-weave@psyb0t` for Codex, `openclaw skills install @psyb0t/go-weave` from ClawHub.
