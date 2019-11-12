## Overview

This page describes how Ground data is structured in [Cloud Firestore](https://firebase.google.com/products/firestore/).

It makes use of JavaScript pseudocode throughout, including
`${templateLiterals}` and `// inline comments`. Some familiarity with these
concepts is assumed.

## Database structure

Cloud Firestore databases are composed of collections (📁). Collections consist
of one or more documents (📄), which themselves may can contain other
collections, and so on ad infinitum. Cloud Firestore's data model is described
in detail at https://firebase.google.com/docs/firestore/data-model.

Ground data is structured in Firestore as follows:

<pre>
📂 projects/
  📄 <a href="#project">${projectId}</a>
  📂 features/
    📄 <a href="#feature">${featureId}</a>
  📂 observations/
    📄 <a href="#observation">${observationId}</a>
📂 users/
  📄 <a href="#user">${userId}</a>
</pre>

## General concepts

For definitions of terminology used throughout this document, see
[Key Concepts](Key-Concepts).

### Missing data

To minimize initial database setup, and to help make clients more resilient against
future changes to the data structure, no collections, documents, or
document fields should be required by clients. Instead, clients should provide reasonable defaults whenever possible, and, when not possible, should fail gracefully by
ignoring the data in question.

### Multilingual strings

User-defined multilingual strings like `title` and `description` are stored as
associative arrays keyed by ISO-639 language code.

> Note: Since multilingual projects are not yet supported, `"_"` is used as an
> interim language key. This may later be replaced with the default language
> code.

## Document structure

### Project

Path: `/projects/${projectId}`

Project settings, form definitions, and ACLs defined by
[project managers](https://github.com/google/ground-platform/wiki/Key-Concepts#project-managers)
are stored in a "Project" document.

Illustrative example:

```javascript
  title: { _: 'Project title' },
  description: { _: 'Project description' },
  owner: 'user1234',
  layers: {
    layer001: {
      name: { _: 'Layer name' },
      zIndex: 1, // Higher z = drawn above other layers.
      forms: {
        formId: {
          elements: [
            {
              id: 'element001',
              label: { _: 'Question 1' },
              required: true,
              type: 'text_field'
            },
            {
              id: 'element002',
              label: { _: 'Question 2' },
              required: false,
              type: 'multiple_choice',
              cardinality: 'select_one',
              options: [
                {
                  code: 'X',
                  label: { _: 'Option 1' }
                },
                // More options...
              ]
            },
            // More elements...
          ]
        }
      }
    }
  },
  acl: {
    user001: 'viewer',
    user002: 'contributor',
    user003: 'manager',
    // More users...
  }
```
