# User roles

The following roles are defined per project unless otherwise stated.

## Manager

Can access all project configuration, sharing, and data collection features for a specific project.

### Owner

The original creator of a project. Project owners are also automatically assigned the Manager role.

**Note:** Features and records are also assigned an owner upon creation.

## Contributor

Depending on project sharing settings set by manager, contributors can add features and records, but can’t change project configuration (feature types, forms, sharing, etc.). The project config determines whether contributors can add new features, or only add records for existing features. Contributors can modify features and records they own (i.e., ones they themselves added), but not those of others.

Managers may also act as contributors.

## Viewer

Read-only access to entire project. The manager can also set projects as public, making anyone (including anonymous users) and owner.

# Core concepts

The following concepts are presented to the user. Internal (implementation) concepts are excluded for brevity.

## Project

A user-defined map consisting of a title, description, ACLs, and the metadata and data described in this section.

## Feature type

A class/type of entity that may be placed on the map and for which data may be collected. Consist of a name, default style (marker and color), permissions (whether contributors may add points, lines, and/or polygons), and a form layout.

## Feature

A single instance of a feature type on a map, e.g. “Household @ location X,Y”, “Forest plot 145-876”. Includes location/shape and zero or more records.

## Form

Definition of the layout of a form that are shown to contributors when collecting data about a particular feature.

## Record

A completed form, filled in with data provided by contributors.