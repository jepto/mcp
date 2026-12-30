# Google Tag Manager MCP server

Connect Google Tag Manager (GTM) to Claude, ChatGPT, Cursor and any other MCP client with the hosted Jepto MCP server. Ask which tags are live, what fires them, what's inside your Custom HTML tags and what's waiting to be published, in plain English.

```
https://mcp.jepto.com
```

There's nothing to install: Jepto hosts the server and you sign in with OAuth. Your data comes from the Tag Manager containers you've connected in Jepto, which Jepto reads once a day, with the same 5 metrics and 30 dimensions you get in Jepto Reports and Data Chat. [Connection steps for each client](https://github.com/jepto/mcp#connect) are in the main README.

## What you can ask

- "List every live tag in Homer's Donuts' container, grouped by type, with what fires each one."
- "Which live tags send Google Ads conversions, and what has to happen on the site for each one to fire?"
- "What's different between the live version and the workspace draft?"
- "Which tags are paused, and which triggers aren't used by any tag?"
- "Pause the old Meta Pixel tag, then create a version called Remove old pixel."

You don't need to name fields or tools. The assistant looks up the fields below with `analytics_schema` and runs the query with `analytics_query`.

## Actions

Besides reading data, the Jepto MCP can make changes in Google Tag Manager. Every action shows a preview first, and nothing changes until you confirm it in the chat.

| Action | What it does |
|---|---|
| `googleTagManagerPauseTag` | Pause a tag in the workspace. Your website doesn't change until you create a version and publish it. |
| `googleTagManagerUnpauseTag` | Unpause a tag in the workspace. Your website doesn't change until you create a version and publish it. |
| `googleTagManagerCreateVersion` | Create a container version from everything waiting in the workspace, including other people's changes. The version isn't live until you publish it. |
| `googleTagManagerPublishVersion` | Publish a version, which makes it live on your website immediately. To roll back, publish an earlier version in Tag Manager. |

`actions_list` returns the current catalog and `actions_execute` runs an action after you confirm it.

## Example query

This is the kind of `analytics_query` call an assistant makes for you. Field names are the same as in Jepto Reports and Data Chat.

```json
{
  "clientId": "<clientId from client_list>",
  "dimensions": [
    "googleTagManager.containers.publicId",
    "googleTagManager.tags.tagId",
    "googleTagManager.tags.name",
    "googleTagManager.tags.type",
    "googleTagManager.tags.paused"
  ],
  "filters": [
    {
      "member": "googleTagManager.tags.scope",
      "operator": "equals",
      "values": [
        "live"
      ]
    }
  ],
  "limit": 100
}
```

## Fields

35 fields (5 metrics, 30 dimensions), from version 1.0.4 of the Jepto data model. `schema.json` in this folder has the same list in machine-readable form.

### Containers

Each connected container, with its public ID, platform and the date Jepto last read it.

#### Metrics

| Field | Label | Aggregation | Format | Description |
|---|---|---|---|---|
| `googleTagManager.containers.containerCount` | Containers | COUNT_DISTINCT |  | Number of distinct Tag Manager containers connected for the selected scope. |

#### Dimensions

| Field | Label | Type | Description |
|---|---|---|---|
| `googleTagManager.containers.snapshotDate` | Snapshot date | time | Date of the latest successful sync of this container from Tag Manager, in UTC. Only the latest snapshot is kept, so this is not the day the container was edited, and older days show no history. |
| `googleTagManager.containers.publicId` | Container ID | string | Public container identifier in the form GTM-XXXXXX, as shown in the Tag Manager interface. |
| `googleTagManager.containers.name` | Container name | string | Name given to the Tag Manager container for the website or app. |
| `googleTagManager.containers.usageContext` | Platform | string | Platform the container is installed on, such as web, iOS or Android. |
| `googleTagManager.containers.workspaceName` | Workspace name | string | Name of the Tag Manager workspace the container configuration was read from. |
| `googleTagManager.containers.rawJson` | Container definition (JSON) | string | The container exactly as Google Tag Manager returns it, as JSON text. Up to 256 KB per row. |

### Tags

Every tag in the live version and in the Default Workspace draft, with what fires or blocks it. Filter on tag scope to see one or the other.

#### Metrics

| Field | Label | Aggregation | Format | Description |
|---|---|---|---|---|
| `googleTagManager.tags.tagCount` | Tags | COUNT_DISTINCT |  | Number of distinct tags in the selected containers. |

#### Dimensions

| Field | Label | Type | Description |
|---|---|---|---|
| `googleTagManager.tags.tagId` | Tag ID | string | Identifier of the tag inside its Tag Manager container. |
| `googleTagManager.tags.name` | Tag name | string | Name of the tag as it appears in the Tag Manager workspace. |
| `googleTagManager.tags.type` | Tag type | string | Kind of tag, such as a Google Analytics, Google Ads or custom HTML tag. |
| `googleTagManager.tags.paused` | Paused | boolean | Whether the tag is paused in this row's scope: the workspace draft (scope workspace) or the live version (scope live). A paused tag does not fire, even when its triggers match. |
| `googleTagManager.tags.scope` | Tag scope | string | Whether the tag belongs to the live container version or to the draft workspace. |
| `googleTagManager.tags.html` | Custom HTML | string | The body of a Custom HTML tag (type html): scripts and pixel IDs. Empty for other tag types. Full text, as Google Tag Manager returns it. |
| `googleTagManager.tags.firingTriggerIds` | Firing trigger IDs | string | IDs of the triggers that fire this tag, in the same container and scope. Filter with equals and one trigger ID to find the tags that use it. |
| `googleTagManager.tags.blockingTriggerIds` | Blocking trigger IDs | string | IDs of the triggers that stop this tag from firing, in the same container and scope. Filter with equals and one trigger ID to find the tags it blocks. |
| `googleTagManager.tags.rawJson` | Tag definition (JSON) | string | The full tag as Google Tag Manager returns it: parameters (including custom HTML and pixel IDs), firing and blocking triggers, consent settings and folder. JSON text, up to 256 KB per row. |

### Triggers

Every trigger in the live version and in the Default Workspace draft.

#### Metrics

| Field | Label | Aggregation | Format | Description |
|---|---|---|---|---|
| `googleTagManager.triggers.triggerCount` | Triggers | COUNT_DISTINCT |  | Number of distinct triggers in the selected containers. |

#### Dimensions

| Field | Label | Type | Description |
|---|---|---|---|
| `googleTagManager.triggers.triggerId` | Trigger ID | string | Identifier of the trigger inside its Tag Manager container. |
| `googleTagManager.triggers.name` | Trigger name | string | Name of the trigger as it appears in the Tag Manager workspace. |
| `googleTagManager.triggers.type` | Trigger type | string | Kind of trigger that decides when tags fire, such as page view, click or custom event. |
| `googleTagManager.triggers.scope` | Trigger scope | string | Whether the trigger belongs to the live container version or to the draft workspace. |
| `googleTagManager.triggers.rawJson` | Trigger definition (JSON) | string | The full trigger as Google Tag Manager returns it: type, filter conditions (including negate flags) and folder. JSON text, up to 256 KB per row. |

### Variables

Every variable in the live version and in the Default Workspace draft.

#### Metrics

| Field | Label | Aggregation | Format | Description |
|---|---|---|---|---|
| `googleTagManager.variables.variableCount` | Variables | COUNT_DISTINCT |  | Number of distinct variables in the selected containers. |

#### Dimensions

| Field | Label | Type | Description |
|---|---|---|---|
| `googleTagManager.variables.variableId` | Variable ID | string | Identifier of the variable inside its Tag Manager container. |
| `googleTagManager.variables.name` | Variable name | string | Name of the variable as it appears in the Tag Manager workspace. |
| `googleTagManager.variables.type` | Variable type | string | Kind of variable, such as a data layer value, a constant or a lookup table. |
| `googleTagManager.variables.scope` | Variable scope | string | Whether the variable belongs to the live container version or to the draft workspace. |
| `googleTagManager.variables.rawJson` | Variable definition (JSON) | string | The full variable as Google Tag Manager returns it: type and parameters. JSON text, up to 256 KB per row. |

### Versions

Published container versions and which one is live. Older versions have a header only, not the tags they contained.

#### Metrics

| Field | Label | Aggregation | Format | Description |
|---|---|---|---|---|
| `googleTagManager.versions.versionCount` | Versions | COUNT_DISTINCT |  | Number of distinct published container versions in the selected containers. |

#### Dimensions

| Field | Label | Type | Description |
|---|---|---|---|
| `googleTagManager.versions.containerVersionId` | Version ID | string | Identifier of the published container version. |
| `googleTagManager.versions.name` | Version name | string | Name given to the published container version. |
| `googleTagManager.versions.description` | Version notes | string | Notes written when the container version was published. |
| `googleTagManager.versions.isLive` | Live | boolean | Whether this container version is the one currently serving the site. |
| `googleTagManager.versions.rawJson` | Version header (JSON) | string | Version header from Tag Manager: name, counts and flags. It does not hold the tags, triggers or variables. JSON text. |

## Links

- [Google Tag Manager on jepto.com](https://www.jepto.com/data-sources/google-tag-manager)
- [Jepto MCP README](https://github.com/jepto/mcp): connecting, tools, security
- [Data Model](https://www.jepto.com/help/data-model)
- [Connect a data source](https://www.jepto.com/help/connect-a-data-source)

<sub>Generated from the Jepto data model by jepto-datamodel-schema/scripts/build_source_pages.py. Don't edit by hand.</sub>
