This page describes how Ground data is structured in [Cloud Firestore](https://firebase.google.com/products/firestore/). For definitions of terminology used throughout this document, please refer to [Key Concepts](Key-Concepts).

## Database hierarchy

Cloud Firestore databases are composed of collections (📁) and  documents (📄). Collections may contain one or more documents, which themselves may can contain other collections, and so on, ad infinitum. For a full explanation see [Cloud Firestore Data Model](https://firebase.google.com/docs/firestore/data-model).

Ground data is organized in Cloud Firestore as follows:

<pre>
📂<a href="#project-documents">projects/</a>
  📄${projectId}
    📂<a href="#feature-documents">features/</a>
      📄${featureId}
    📂<a href="#observation-documents">observations/</a>
      📄${observationId}
📂<a href="#user-documents">users/</a>
  📄${userId}
</pre>

Where `${projectId}`, `${featureId}`, `${observationId}`, etc., indicate zero or more documents keyed by auto-generated UUIDs.

## User-controlled i18n

User-defined multilingual strings like `title` and `description` are stored as
associative arrays keyed by ISO-639 language code.

## Document structure

### Projects
Path: `/projects/${projectId}`

Project settings, form definitions, and ACLs defined by
[project managers](https://github.com/google/ground-platform/wiki/Key-Concepts#project-managers) are stored in documents with the following structure:

```javascript
{
  title: { 'en': 'Project title' },
  description: { 'en': 'Project description' },
  owner: 'user1234',
  layers: {
    layer001: {
      name: { 'en': 'Layer name' },
      zIndex: 1,
      forms: {
        formId: {
          elements: [
            {
              id: 'element001',
              label: { 'en': 'Question 1' },
              required: true,
              type: 'text_field'
            },
            {
              id: 'element002',
              label: { 'en': 'Question 2' },
              required: false,
              type: 'multiple_choice',
              cardinality: 'select_one',
              options: [
                {
                  code: 'A',
                  label: { 'en': 'Option A' }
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
}
```

### Features

```javascript
{
  location: {
    latitude: -74.0060,
    longitude: 40.7128
  },
  layerId: 'layer1234'
}
```

### Observations

TODO: Merge in description from https://github.com/google/ground-platform/issues/9.
