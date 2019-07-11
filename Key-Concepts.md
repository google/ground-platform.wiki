The following key concepts are visible to the user. Implementation details are excluded from this page for brevity.

# Overview

In Ground, all data and configuration is associated with a [project](#project). Each project contains one or more [layers](#layers), which in turn may contain many [map features](#features). Depending on each layer's configuration, [contributors](#contributors) may provide [observations](#observations) about each feature using a form defined by the project [manager](#manager).

Summarizing, the main hierarchy of entities or "things" in Ground is:

* [Project](#project)
  * [Layers](#layers)
    * [Features](#features) 
      * [Observations](#observations)

# Project

A data collection project, consisting of a map with a title, description, sharing options, configuration, and the data described below.

## Layers

Layers are collections of vector map features (points, lines, and polygons) show on the map. They are defined by and controlled by managers, who can do any or all of the following:

* Import a set of "predefined" [features](#features) into a layer in bulk when setting up the project.
* Configure each layer to allow [contributors](#contributors) to add their own points, lines, and/or polygons to the layer.
* Define a default style (marker and color) to be used when new features are added by contributors or in bulk by managers (e.g., imported from CSV).

> _Layers_ were previously referred to as _Feature types_. The two are still roughly synonymous, but their usage may diverge over time given they have slightly different scopes.

### Form layout

For each layer, managers may optionally design a form to be used by contributors for providing [observations](#observations) about features in that layer.

### Features

Point, lines, or polygons in layer, e.g. “Household @ location X,Y”, “Forest plot 145-876”. Each includes a geometry (location, shape) and zero or more [observations](#observations). Feature may be added to a layer by contributors and/or loaded in bulk by project managers.

#### Observations

Data about a particular feature, gathered by contributors using the [form](#form-layout) provided by the project manager.

> _Observations_ were previously referred to as _Records_. This may still exist in some code and documentation; the two are synonymous.

# User roles

The following roles are defined per project unless otherwise stated.

## Owner

The original creator of a project. Project owners are also automatically assigned the Manager role.

**Note:** Features and observations are also assigned an owner upon creation.

## Managers

Can access all project configuration and sharing options for a specific project. In addition, they can do anything contributors can do, therefore all mentions of actions done by contributors also implicitly includes managers.

## Contributors

Depending on project sharing and layer options specified by managers, contributors can add features to existing map layers and/or observations to existing features.

Contributors are not allowed to see or edit the project configuration (layers, forms, sharing, etc.). Only managers can determine whether contributors may add new features and/or observations.

Contributors may modify features and observations they own (i.e., ones they themselves added), but not those of others.

## Viewers

Users with read-only access to the entire project. If the manager sets the project as public, anyone (including anonymous users) may be viewers.
