# Schema Validator

**JSON/YAML Data Validation Plugin for Minecraft with Skript Integration**

---

## What is Schema Validator?

Schema Validator is a powerful and flexible data validation system designed for Minecraft servers. It allows developers to define complex data structures using JSON schemas and validate data at runtime.

### Why Use It?

- ✅ **Robust Validation** - Define clear rules for your data
- ✅ **Skript Integration** - Native commands and expressions for Skript
- ✅ **JSON and YAML Support** - Choose your preferred format
- ✅ **Schema Composition** - Use allOf and anyOf for advanced validation
- ✅ **Separate INTEGER Type** - Strict integer number validation
- ✅ **Open Source** - Free and transparent

---

## Key Features

### 📋 Separate INTEGER Type

Strict integer number validation, separate from NUMBER type:

```json
{ "type": "integer", "minimum": 1, "maximum": 100 }
```

Technical difference: `integer` accepts only whole numbers, while `number` accepts only decimals.

### 🔗 Schema Composition

**allOf** - Data must validate against ALL schemas:

```json
{
  "allOf": [
    { "type": "string" },
    { "minLength": 3 }
  ]
}
```

**anyOf** - Data must validate against AT LEAST ONE schema:

```json
{
  "anyOf": [
    { "type": "string" },
    { "type": "integer" }
  ]
}
```

### 🏗️ System Architecture

Complete validation flow:
1. Schema loading (JSON/YAML)
2. Cache registration
3. Dispatcher for specific validator
4. Validation by type (Object, Array, Primitive)
5. Detailed error return

### 📚 Complete API Reference

All classes and methods documented:
- `Schema` - Schema model
- `SchemaType` - Supported data types
- `Validator` - Validation interface
- `ValidationError` - Error details
- `SchemaRegistry` - Schema cache

---

## Navigation

### Getting Started

| Page | Description |
|--------|-------|
| [Installation](installation.md) | How to install the plugin |
| [Quick Start](quickstart.md) | 5-minute tutorial |
| [Configuration](configuration.md) | Configuration options |

### Technical Documentation

| Page | Description |
|--------|-------|
| [Architecture](architecture.md) | Internal system architecture |
| [API Reference](api-reference.md) | Complete API reference |
| [Construction](construction.md) | How to build valid schemas |

### Reference

| Page | Description |
|--------|-------|
| [JSON Schema](reference/json-schema.md) | Supported keywords |
| [Data Types](reference/data-types.md) | Data types |
| [Schema Composition](reference/schema-composition.md) | allOf and anyOf |
| [Skript Syntax](reference/skript-syntax.md) | Commands and expressions |

### Tutorials

| Page | Description |
|--------|-------|
| [Player Data](tutorials/player-data-validation.md) | Player data system |
| [Custom Blocks](tutorials/custom-blocks.md) | Using patternProperties |
| [Inventory](tutorials/inventory-validation.md) | Inventory system |

### Guides

| Page | Description |
|--------|-------|
| [Integration Guide](guides/integration.md) | Integrate into external projects |

---

## Quick Installation

### 1. Download the Plugin

Place the `.jar` file in your server's `plugins` folder.

### 2. Configure Schemas

Create schemas in the `schemas` folder:

```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "level": { "type": "integer", "minimum": 1 }
  },
  "required": ["name"]
}
```

### 3. Use in Skript

```skript
validate yaml "playerdata/%player%" using schema "player"
set {_errors::*} to last schema validation errors

if size of {_errors::*} is 0:
    broadcast "Valid data!"
else:
    loop {_errors::*}:
        broadcast "Error: %loop-value%"
```

---

## Contributing

### Report Issues

Found a bug? Open an issue at:
🔗 https://github.com/MaiconJh/Schema-Validator/issues

### Contribute Code

1. Fork the repository
2. Create a branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

### Documentation

The documentation is in the `docs/` folder of the main repository and also available here in the wiki.

---

## Support

- ❓ **FAQ**: [Frequently Asked Questions](faq.md)
- 📧 **Email**: Support through GitHub
- 💬 **Community**: GitHub Issues

---

## License

This project is under the MIT license. See the LICENSE file for details.

---

*Last updated: 2026-03-19*
