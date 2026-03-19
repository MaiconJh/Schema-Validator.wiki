# Schema Validator - User Guide

**Simple YAML/JSON Schema Validation for Minecraft**

---

## What is Schema Validator?

Schema Validator helps you validate data files on your Minecraft server. Define what your data should look like using simple schemas, and the plugin will check if the data is valid.

---

## Quick Start

### 1. Install the Plugin

Drop the `.jar` file into your server's `plugins` folder and restart.

### 2. Create a Schema

Create a `.json` file in your `plugins/SchemaValidator/schemas/` folder:

```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "level": { "type": "integer" },
    "health": { "type": "number" }
  },
  "required": ["name"]
}
```

### 3. Validate Data

Use the Skript command:

```skript
validate yaml "playerdata/%player%" using schema "myfile"
set {_errors::*} to last schema validation errors

if size of {_errors::*} is 0:
    broadcast "Data is valid!"
else:
    broadcast "Validation failed!"
```

---

## Basic Schema Types

### String (Text)

```json
{ "type": "string" }
```

### Integer (Whole Numbers)

```json
{ "type": "integer" }
```

### Number (Decimals)

```json
{ "type": "number" }
```

### Boolean

```json
{ "type": "boolean" }
```

### Object

```json
{ "type": "object" }
```

### Array

```json
{ "type": "array" }
```

---

## Common Examples

### Player Data

```json
{
  "type": "object",
  "properties": {
    "username": { "type": "string" },
    "level": { "type": "integer", "minimum": 1 },
    "class": { "type": "string", "enum": ["warrior", "mage", "archer"] }
  },
  "required": ["username", "level"]
}
```

### Inventory Item

```json
{
  "type": "object",
  "properties": {
    "slot": { "type": "integer", "minimum": 0, "maximum": 53 },
    "material": { "type": "string" },
    "amount": { "type": "integer", "minimum": 1, "maximum": 64 }
  }
}
```

### Player Stats

```json
{
  "type": "object",
  "properties": {
    "health": { "type": "number", "minimum": 0 },
    "mana": { "type": "number", "minimum": 0 },
    "xp": { "type": "integer", "minimum": 0 }
  }
}
```

---

## Validation Rules

### Required Fields

```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "age": { "type": "integer" }
  },
  "required": ["name"]
}
```

### Number Ranges

```json
{
  "type": "integer",
  "minimum": 1,
  "maximum": 100
}
```

### String Length

```json
{
  "type": "string",
  "minLength": 3,
  "maxLength": 20
}
```

### Specific Values (Enum)

```json
{
  "type": "string",
  "enum": ["warrior", "mage", "archer"]
}
```

### Pattern (Regex)

```json
{
  "type": "string",
  "pattern": "^[a-z][a-z0-9_]*$"
}
```

---

## Troubleshooting

### "Schema not found"

Make sure your schema file is in `plugins/SchemaValidator/schemas/` and has a `.json` extension.

### "Validation failed"

Check your data file against the schema. Common issues:
- Missing required fields
- Wrong data type (e.g., text where number is expected)
- Value outside allowed range

### "Invalid JSON"

Your schema file has syntax errors. Use a JSON validator to check.

---

## Need More Help?

- **For advanced schema features**: See the [Developer Documentation](https://github.com/MaiconJh/Schema-Validator/blob/main/docs/README.md)
- **Report issues**: [GitHub Issues](https://github.com/MaiconJh/Schema-Validator/issues)

---

*Last updated: 2026-03-19*
