# Schema Validator

**Plugin de validação de dados JSON/YAML para Minecraft com integração Skript**

---

## O que é o Schema Validator?

Schema Validator é um sistema de validação de dados poderoso e flexível projetado para servidores Minecraft. Ele permite que desenvolvedores definam estruturas de dados complexas usando schemas JSON e valide dados em tempo de execução.

### Por que usar?

- ✅ **Validação robusta** - Defina regras claras para seus dados
- ✅ **Integração Skript** - Comandos e expressões nativas para Skript
- ✅ **Suporte a JSON e YAML** - Escolha o formato que preferir
- ✅ **Composição de schemas** - Use allOf e anyOf para validação avançada
- ✅ **Tipo INTEGER separado** - Validação estrita de números inteiros
- ✅ **Código aberto** - Gratuito e transparente

---

## Principais Funcionalidades

### 📋 Tipo INTEGER Separado

Validação estrita de números inteiros, separado do tipo NUMBER:

```json
{ "type": "integer", "minimum": 1, "maximum": 100 }
```

Diferença técnica: `integer` aceita apenas números inteiros, enquanto `number` aceita apenas decimais.

### 🔗 Composição de Schemas

**allOf** - Dados devem validar contra TODOS os schemas:

```json
{
  "allOf": [
    { "type": "string" },
    { "minLength": 3 }
  ]
}
```

**anyOf** - Dados devem validar contra PELO MENOS UM schema:

```json
{
  "anyOf": [
    { "type": "string" },
    { "type": "integer" }
  ]
}
```

### 🏗️ Arquitetura do Sistema

Fluxo completo de validação:
1. Carregamento do schema (JSON/YAML)
2. Registro em cache
3. Dispatador para validador específico
4. Validação por tipo (Object, Array, Primitive)
5. Retorno de erros detalhados

### 📚 Referência Completa da API

Todas as classes e métodos documentados:
- `Schema` - Modelo do schema
- `SchemaType` - Tipos de dados suportados
- `Validator` - Interface de validação
- `ValidationError` - Detalhes do erro
- `SchemaRegistry` - Cache de schemas

---

## Navegação

### Primeiros Passos

| Página | Descrição |
|--------|-----------|
| [Installation](installation.md) | Como instalar o plugin |
| [Quick Start](quickstart.md) | Tutorial em 5 minutos |
| [Configuration](configuration.md) | Opções de configuração |

### Documentação Técnica

| Página | Descrição |
|--------|-----------|
| [Architecture](architecture.md) | Arquitetura interna do sistema |
| [API Reference](api-reference.md) | Referência completa da API |
| [Construction](construction.md) | Como construir schemas válidos |

### Referência

| Página | Descrição |
|--------|-----------|
| [JSON Schema](reference/json-schema.md) | Keywords suportadas |
| [Data Types](reference/data-types.md) | Tipos de dados |
| [Schema Composition](reference/schema-composition.md) | allOf e anyOf |
| [Skript Syntax](reference/skript-syntax.md) | Comandos e expressões |

### Tutoriais

| Página | Descrição |
|--------|-----------|
| [Player Data](tutorials/player-data-validation.md) | Sistema de dados de jogador |
| [Custom Blocks](tutorials/custom-blocks.md) | Usando patternProperties |
| [Inventory](tutorials/inventory-validation.md) | Sistema de inventário |

### Guias

| Página | Descrição |
|--------|-----------|
| [Integration Guide](guides/integration.md) | Integrar em projetos externos |

---

## Instalação Rápida

### 1. Baixe o Plugin

Coloque o arquivo `.jar` na pasta `plugins` do seu servidor.

### 2. Configure os Schemas

Crie schemas na pasta `schemas`:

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

### 3. Use no Skript

```skript
validate yaml "playerdata/%player%" using schema "player"
set {_errors::*} to last schema validation errors

if size of {_errors::*} is 0:
    broadcast "Dados válidos!"
else:
    loop {_errors::*}:
        broadcast "Erro: %loop-value%"
```

---

## Contribuição

### Reportar Problemas

Encontrou um bug? Abre uma issue em:
🔗 https://github.com/MaiconJh/Schema-Validator/issues

### Contribuir Código

1. Fork o repositório
2. Crie uma branch (`git checkout -b feature/nova-funcionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

### Documentação

A documentação está na pasta `docs/` do repositório principal e também disponível aqui na wiki.

---

## Suporte

- ❓ **FAQ**: [Perguntas Frequentes](faq.md)
- 📧 **Email**: Suporte através do GitHub
- 💬 **Comunidade**: Issues do GitHub

---

## Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para detalhes.

---

*Última atualização: 2026-03-19*
