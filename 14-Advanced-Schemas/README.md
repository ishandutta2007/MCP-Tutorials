# Chapter 14: Advanced Schemas

In our earlier chapter on schema definition, we covered the basics of defining the inputs and outputs for your AI model. Now, it's time to explore some more advanced schema techniques that will allow you to handle more complex and dynamic data structures.

This chapter will introduce you to concepts like conditional logic, recursive schemas, and schema referencing.

## The Limitations of Basic Schemas

Basic schemas are great for simple, well-defined tasks. But what if the structure of your output depends on the input? Or what if you need to work with nested, self-referential data like a file system tree?

This is where advanced schemas come in.

## Conditional Logic in Schemas

Some advanced schema formats allow you to define conditional logic, where the structure of the schema can change based on the value of a particular field. This is often done using keywords like `if`/`then`/`else` or `oneOf`/`anyOf`/`allOf`.

### Example: A Dynamic Response Schema

Imagine you have a tool that can either return a successful result or an error. You can use a conditional schema to define the two possible output formats.

```json
{
  "output": {
    "oneOf": [
      {
        "type": "object",
        "properties": {
          "status": {
            "const": "success"
          },
          "data": {
            "type": "string",
            "description": "The successful result."
          }
        },
        "required": ["status", "data"]
      },
      {
        "type": "object",
        "properties": {
          "status": {
            "const": "error"
          },
          "error_message": {
            "type": "string",
            "description": "The error message."
          }
        },
        "required": ["status", "error_message"]
      }
    ]
  }
}
```

This schema tells the model that the output must be one of the two specified object shapes, depending on the value of the `status` field.

## Recursive Schemas

Recursive schemas allow you to define data structures that can contain themselves. This is useful for representing hierarchical data like trees, nested lists, or file systems.

### Example: A File System Schema

Let's say we want to represent a file system directory. A directory can contain files and other directories. We can define this using a recursive schema.

```json
{
  "definitions": {
    "node": {
      "type": "object",
      "properties": {
        "name": { "type": "string" },
        "type": { "enum": ["file", "directory"] },
        "children": {
          "type": "array",
          "items": { "$ref": "#/definitions/node" }
        }
      },
      "required": ["name", "type"]
    }
  },
  "output": {
    "$ref": "#/definitions/node"
  }
}
```

In this example, the `children` property of a `node` is an array of other `node` objects. The `$ref` keyword is used to create the recursive reference.

## Schema Referencing and Composition

To keep your schemas organized and reusable, you can break them down into smaller, more manageable components and then compose them together.

Most schema formats provide a way to define a schema in one file and then reference it from another.

### Example: A Reusable Address Schema

You might have a standard `address` schema that you use in multiple places in your application.

**`address.json`:**
```json
{
  "type": "object",
  "properties": {
    "street": { "type": "string" },
    "city": { "type": "string" },
    "state": { "type": "string" },
    "zip_code": { "type": "string" }
  },
  "required": ["street", "city", "state", "zip_code"]
}
```

Then, in your main schema, you can reference the `address.json` schema:

**`user_profile.json`:**
```json
{
  "output": {
    "type": "object",
    "properties": {
      "name": { "type": "string" },
      "email": { "type": "string" },
      "shipping_address": { "$ref": "address.json" }
    },
    "required": ["name", "email", "shipping_address"]
  }
}
```

This makes your schemas more modular, maintainable, and easier to read.

## Mastering the Schema

By mastering these advanced schema techniques, you can create MCP applications that are more flexible, more powerful, and capable of handling a much wider range of tasks and data structures.

In the next chapter, we'll look at how to integrate your MCP application with popular AI frameworks, starting with LangChain.
