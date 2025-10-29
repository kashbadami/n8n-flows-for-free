# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repository contains a collection of free n8n workflow automation files that are published to GitHub for public use. Each workflow is a standalone JSON file that can be imported directly into n8n.

## n8n Workflow Structure

n8n workflows are stored as JSON files with the following top-level structure:

- **name**: Human-readable workflow name
- **nodes**: Array of workflow nodes (steps)
- **connections**: Object defining how nodes connect to each other
- **pinData**: Optional data pinned to nodes for testing
- **settings**: Workflow execution settings (e.g., `executionOrder: "v1"`)
- **staticData**: Persistent data storage for the workflow
- **tags**: Array of tag strings for organization
- **triggerCount**: Number of times workflow has been triggered
- **updatedAt**: ISO timestamp of last update
- **versionId**: Workflow version identifier

### Node Structure

Each node in the `nodes` array contains:

- **id**: Unique identifier (kebab-case recommended)
- **name**: Display name shown in n8n UI
- **type**: Node type (e.g., `n8n-nodes-base.httpRequest`, `n8n-nodes-base.set`)
- **typeVersion**: Version of the node type
- **position**: `[x, y]` coordinates for visual canvas placement
- **parameters**: Node-specific configuration (varies by node type)
- **notes**: Optional documentation explaining the node's purpose
- **credentials**: Optional credential references for authentication

### Connections Structure

The `connections` object maps source node names to their target nodes:

```json
{
  "Source Node Name": {
    "main": [
      [
        {
          "node": "Target Node Name",
          "type": "main",
          "index": 0
        }
      ]
    ]
  }
}
```

- Each node can have multiple output branches (array of arrays)
- The outer array represents different output types (usually just `main`)
- The inner array represents branching paths (e.g., IF node has true/false branches)
- `index: 0` is the primary input, used for merge operations

### n8n Expressions

n8n uses a special expression syntax in node parameters:

- **`={{ expression }}`**: Standard expression that references data from previous nodes
- **`$json`**: Current item's JSON data
- **`$json.fieldName`**: Access specific field in current item
- **`$('Node Name').item.json`**: Reference data from a specific node
- **`$('Node Name').item.json.fieldName`**: Access specific field from a named node
- **Optional chaining**: `$json.field?.subfield?.[0]` for safe property access

## Working with Workflows

### Validating Workflow Files

When reviewing or modifying workflows:

1. Ensure all node IDs are unique
2. Verify all connections reference existing node names (must match exactly)
3. Check that credential references are properly documented in node notes
4. Validate that expressions use proper n8n syntax
5. Ensure position coordinates are logical for visual flow

### Common Node Types

- **n8n-nodes-base.httpRequest**: HTTP API calls
- **n8n-nodes-base.set**: Data transformation and field assignment
- **n8n-nodes-base.if**: Conditional branching
- **n8n-nodes-base.merge**: Combine data from multiple paths
- **n8n-nodes-base.spreadsheetFile**: Read/write Excel files
- **n8n-nodes-base.writeFile**: Save files to disk

### Credential Handling

Workflows reference credentials by ID and name but do NOT contain actual secrets:

```json
"credentials": {
  "httpHeaderAuth": {
    "id": "1",
    "name": "Socrata API Token"
  }
}
```

Users must configure these credentials separately in their n8n instance. Always document required credentials in workflow notes or a separate README.

## File Naming Convention

Workflow files should use kebab-case naming that describes their purpose:
- `ct-business-lookup-enrichment.json`
- `email-automation-workflow.json`
- `data-transformation-pipeline.json`
