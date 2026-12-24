---
title: "Organization models"
description: "Configure models and credentials shared by every project."
---

`sovara org models` configures the models Sovara uses for every project in your
organization; no project is needed. The three tiers are `primary` (Smart), `helper`
(Fast) and `decision`.

## Inspect

```bash
sovara org models get
sovara org models get helper
sovara org models catalog --tier decision
sovara org models discover --local-provider ollama --base-url http://localhost:11434
```

`get` reports the organization, revision, permissions, which credentials are set,
and whether each tier was verified. Secrets are never returned. `catalog` lists
models, provider requirements, and presets.

Discovery runs on the **Sovara server**, so `localhost` means the server, not your
computer. Use manual model names when discovery is unsupported.

## Configure

```bash
sovara org models set --file /secure/path/model-settings.json
sovara org models set --file -  # Read JSON from stdin
```

This example configures two tiers and their shared key atomically:

```json
{
  "tiers": {
    "primary": {"connection_type": "third_party_api", "model_name": "openai/gpt-5.6-sol"},
    "helper": {"connection_type": "third_party_api", "model_name": "openai/gpt-5.6-terra"}
  },
  "provider_api_keys": {"openai": "YOUR_KEY"}
}
```

Supply complete configurations for selected tiers; omitted tiers stay unchanged.
Each needs `connection_type` and `model_name`. Model prefixes identify third-party
vendors; local models also need `local_provider` and `base_url`. Check `catalog`
for provider-specific fields; Vertex credentials are a service account key as a
JSON string.

Omitting a tier's secrets keeps the saved ones if the provider is unchanged; other
fields are replaced. Saves and key rotations verify affected models and can
incur provider charges. If verification fails, nothing is saved.

- Set or rotate shared keys with `provider_api_keys`; `{"provider_api_keys":{"openai":null}}` deletes one.
- An Azure OpenAI, Azure AI, LiteLLM or Palantir `base_url` that no current model of that provider uses needs the provider's key in the same update.
- `{"delete_credentials":["primary"]}` removes that tier's AWS/Vertex credentials. Do not also configure the tier in the same update.
- Deleting a tier's AWS/Vertex credentials marks that tier unverified. Deleting a shared key leaves the tiers that use it verified, but they run only in projects that have saved their own key. Shared keys also serve [recorded-step reruns](/cli/replay-keys).

### Project keys

A project admin can save the project's own key for any provider these tiers call
with an API key, in the web app under **Settings → Models** in the project's settings. Sovara checks
the key against every tier that uses the provider before saving it, and from then
on that project's model calls and step reruns use it instead of the shared key.
If the organization moves a provider to a `base_url` none of its models use, projects' own
keys for that provider are deleted. Those projects use the shared key until they save their
own again.
To have every project bring its own key, configure and verify the tiers with a
shared key, then delete the shared key.

Keep credential files outside version control.

### LiteLLM

Prefix a model name configured in your LiteLLM proxy with `litellm/` and set
`base_url` to the proxy:

```json
{
  "tiers": {
    "primary": {
      "connection_type": "third_party_api",
      "model_name": "litellm/openai/gpt-5.6-sol",
      "base_url": "https://litellm.example.com"
    }
  },
  "provider_api_keys": {"litellm": "YOUR_LITELLM_KEY"}
}
```

The **Sovara server** must be able to reach the proxy. Steps recorded under
`base_url` can be [rerun](/cli/replay-keys) with the same key. Use the URL without
`/v1` if your agents call both `/v1/...` and unprefixed paths. LiteLLM can serve
every tier except `decision`.

## Verify

```bash
sovara org models verify helper
sovara org models verify --all
```

Verification can incur provider charges; `--all` includes incomplete tiers.
Failures return per-tier results and a nonzero exit status, and leave tiers that
were already verified in use. Success enables unverified tiers.

## Permissions and concurrent edits

Changing models requires an organization admin, or on a self-hosted deployment a
project admin. `get` returns
`can_manage` and `manage_requirement`.

Use `--expected-org-id` and `--expected-revision` to guard scripted writes
(or `expected_org_id` / `expected_revision` in JSON). Without a revision, the CLI
fetches the current organization and revision. Supply both guards when editing an
earlier snapshot. A stale write returns `revision_conflict`; read and reconcile
before retrying. After a connection failure, check whether the write committed
before retrying.
