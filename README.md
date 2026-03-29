# screen-automation-data

Site profiles, workflow definitions, and configuration data for the [screen-automation](https://github.com/Salamandastron1/llm-config/tree/main/mcp-servers/screen-automation) platform.

## Structure

```
sites/           — Per-domain YAML profiles (auth, interaction tiers, known issues)
workflows/       — Multi-step YAML workflow definitions
```

## Site Profile Schema

```yaml
domain: example.com
auth:
  method: lp_extension | lp_cli | keychain | manual
  vault_id: "..."
interaction:
  default_tier: dom | viewport | vision | native
  overrides:
    feature_name: tier
known_issues:
  - id: unique_id
    description: "..."
    workaround: "..."
workflows:
  - workflow_name
```

## Workflow Schema

```yaml
name: workflow_name
domain: example.com
params:
  key: default_value
steps:
  - action: click | type | fill | navigate | wait | screenshot | evaluate
    target: "page_url|selector_or_text"
    value: "{{param}}"
    wait_condition: "JS expression"
    tier: dom | viewport | vision | native
    retry: 3
```

## Usage

Site profiles are loaded by the screen-automation MCP server at startup.
Workflows are executed via `sa_workflow` MCP tool or `WorkflowEngine.run_workflow()`.
