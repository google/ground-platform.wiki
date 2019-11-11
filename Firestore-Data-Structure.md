## Overview

This page describes how Ground data is structured in Cloud Firestore.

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

To minimize initial database setup, and to help make clients more robust to
future changes to the evolving data structure, no collections, documents, or
document fields should be required by clients. Instead, clients should either
provide reasonable defaults, and when not possible, should fail gracefully by
ignoring the data in question.

### Multilingual strings

User-defined multilingual strings like `title` and `description` are stored as
associative arrays keyed by ISO-639 language code.

> Note: Since multilingual projects are not yet supported, `"_"` is used as an
> interim language key. This may later be replace with the default language
> code.

## Document structure

### Project

Path: `/projects/${projectId}`

Project settings, form definitions, and ACLs defined by
[project managers](https://github.com/google/ground-platform/wiki/Key-Concepts#project-managers)
are stored in the "Project" document:

```javascript
{
  // Project title(s)
  title: { ... },
  // Project description(s).
  description: { ... },
  // Layers defined for this project.
  layers: {
    // Keyed by layerId:
    `${layerId}`: {
      // Layer name(s).
      name: { ... },
      // Rendering order, with higher numbered layers appearing on top.
      zIndex: ...,
      // Form layouts/definitions.
      forms: {
        // Note: Clients currently only support a single form per layer.
        `${formId}`: {
          // Ordered list of form elements.
          elements: [
            {
              // UUID of form element.
              id: `${elementId}`,
              // Form field label(s).
              label: { ... },
              // Is this field required?
              required: true | false,
              // Type of form element.
              type: "text_field" | "multiple_choice",
              // For "multiple_choice" elements:
              cardinality: "select_one" | "select_many",
              // List of valid options, for "multiple_choice" elements only:
              options: [
                {
                  // User-defined code to be used as value when selected.
                  code: "...",
                  // User-defined label(s) for a specific option.
                  label: { ... }
                },
                ...
              ],
            },
            ...
          ],
      },
    },
  },
  // Object mapping users to project role.
  acl: {
    `${userId}`: 
      // User role, one of:
      //  "viewer": Read-only access.
      //  "contributor": May submit new features and observations.
      //  "manager": May manage layers, form, schema.
  },
}
```
