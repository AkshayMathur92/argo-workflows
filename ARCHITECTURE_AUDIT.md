# Architecture Analysis Report: argo-workflows

## 1. The Authoring Experience (Friction Analysis)
* **Identity:** `ExecutorPlugin` (conceptually), which maps to the `Plugin` struct in `pkg/plugins/spec/plugin_types.go`. It is serialized/deserialized via a `ConfigMap` with a specific label.
* **Boilerplate Requirement:** A developer must create a containerized application running an HTTP server. It must handle `POST` requests to `/api/v1/template.execute`. The configuration is defined in a YAML file with `kind: ExecutorPlugin` (which is converted to a ConfigMap).
* **Input Definition:** The node accepts a generic JSON object. The strict input schema is not enforced by the engine but is passed as `args['template']['plugin']` in the JSON payload. The outer wrapper is `ExecuteTemplateArgs`.

## 2. Discovery & Loading
* **Mechanism:** Dynamic. The controller watches for `ConfigMap` resources with the label `workflows.argoproj.io/configmap-type=ExecutorPlugin` in the workflow's namespace and the controller's namespace.
* **Binding:** By String ID. The user references the plugin in the workflow template using the plugin's name as a key: `plugin: { <plugin-name>: { ... } }`.

## 3. The Execution Model (Physics)
* **Isolation Strategy:** Process-Level. The plugin runs as a sidecar container within the `agent` pod (which is separate from the workflow controller but runs alongside the task execution).
* **Invocation:** HTTP Call to localhost. The main executor agent calls the sidecar plugin via HTTP on the configured port (e.g., `http://localhost:<port>/api/v1/template.execute`).
* **Payload:** `ExecuteTemplateArgs` JSON object. This structure is defined in `docs/executor_swagger.md` and implicitly in the codebase, containing the `workflow` and `template` context.

## 4. Operational Limits
* **Stability Risk:** If the custom node code (sidecar) crashes, it fails the specific workflow step but does not crash the main workflow controller. Infinite loops would consume resources allocated to the sidecar container (controlled by resource limits in the plugin spec).
* **Versioning:** The architecture does not support running two versions of the same node logic simultaneously with explicit version binding. Discovery is by name; a plugin in the workflow's namespace shadows one in the system namespace, but concurrent usage of "v1" and "v2" requires naming them differently (e.g., `my-plugin-v1`, `my-plugin-v2`).

## 5. Evidence Summary
| Feature | Implementation Detail | File/Class Evidence |
| :--- | :--- | :--- |
| **Interface** | Plugin struct definition and ConfigMap conversion logic | `pkg/plugins/spec/plugin_types.go` |
| **Discovery** | Controller logic to fetch executor plugins from ConfigMaps | `workflow/controller/agent.go` (see `getExecutorPlugins`) |
| **Isolation** | Agent pod creation including plugin sidecars | `workflow/controller/agent.go` (see `createAgentPod`) |
| **Payload** | API contract for the plugin execution | `docs/executor_swagger.md` |
