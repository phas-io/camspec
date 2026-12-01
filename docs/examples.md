---
title: Examples
nav_order: 8
---

{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Example 0: Bare minimum example

You can download an [example, fully formed CAMSPEC file here.](https://camspec.org/examples/1.0.0/bare-minimum.camspec)

```json
{
    "$schema": "https://camspec.org/schema/1.2.0/camspec.json",
    "version": "1.2.0",
    "manifest": [
        {
            "id": "550e8400-e29b-41d4-a716-446655440000",
            "file": "critical_part.stl",
            "quantity": 5,
            "units": "MM"
        },
        {
            "id": "550e8400-e29b-41d4-a716-446655440020",
            "file": "critical_part.stl",
            "quantity": 3,
            "units": "MM"
        },
        {
            "id": "550e8400-e29b-41d4-a716-446655440001",
            "file": "support_bracket.stl",
            "quantity": 5,
            "units": "MM"
        }
    ],
    "constraints": [],
    "globalConstraints": []
}

```

## Example 1: Basic Multi-Part Print

```json
{
  "$schema": "https://camspec.org/schema/1.2.0/camspec.json",
  "version": "1.2.0",
  "manifest": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "file": "critical_part.stl",
      "format": "STL_ASCII",
      "name": "Precision Surface Part",
      "priority": 100,
      "quantity": 5,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
	        1, 0, 0, 
	        0, 1, 0, 
	        0, 0, 1
        ],
        "translation": [0, 0, 0]
      }
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "file": "support_bracket.stl",
      "format": "STL_ASCII",
      "name": "Support Bracket",
      "priority": 50,
      "quantity": 1,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
	        1, 0, 0, 
	        0, 1, 0, 
	        0, 0, 1
        ],
        "translation": [0, 0, 0]
      }
    }
  ],
  "constraints": [
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440000",
      "type": "FORBIDDEN_ORIENTATION",
      "value": {
        "normals": [[0, 0, 1]],
        "tolerance": 10,
        "units": "DEG"
      }
    }
  ],
  "globalConstraints": [
    {
      "type": "MIN_PART_DISTANCE",
      "value": {
        "distance": 2.0,
        "units": "MM"
      }
    }
  ],
  "optimization": {
    "strategy": "MINIMIZE_HEIGHT",
    "weight": 1.0
  }
}

```

## Example 2: Mixed Priority Parts

```json
{
  "$schema": "https://camspec.org/schema/1.2.0/camspec.json",
  "version": "1.2.0",
  "manifest": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440002",
      "file": "housing.step",
      "format": "STEP",
      "name": "Main Housing",
      "priority": 100,
      "quantity": 5,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
	        1, 0, 0, 
	        0, 1, 0, 
	        0, 0, 1
        ],
        "translation": [0, 0, 0]
      }
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440003",
      "file": "cover.step",
      "format": "STEP",
      "name": "Cover Plate",
      "priority": 100,
      "quantity": 5,
      "units": "IN",
      "referenceTransform": {
        "rotation": [
	        1, 0, 0, 
	        0, 1, 0, 
	        0, 0, 1
        ],
        "translation": [0, 0, 0]
      }
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440004",
      "file": "spacer.stl",
      "format": "STL_ASCII",
      "name": "Optional Spacer",
      "priority": 25,
      "quantity": 5,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
	        1, 0, 0, 
	        0, 1, 0, 
	        0, 0, 1
        ],
        "translation": [0, 0, 0]
      }
    }
  ],
  "constraints": [
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440002",
      "type": "FIXED_LOCATION",
      "value": {
        "x": 0,
        "y": 0,
        "z": 0,
        "units": "MM"
      }
    }
  ],
  "globalConstraints": [
    {
      "type": "VOLUME_BASED_SPACING",
      "value": {
        "smallParts": {
          "maxVolume": 125000,
          "minSpacing": 2,
          "units": "MM"
        },
        "largeParts": {
          "minVolume": 1000000,
          "minSpacing": 5,
          "units": "MM"
        }
      }
    }
  ],
  "optimization": {
    "strategy": "MAXIMIZE_DENSITY",
    "weight": 1.0
  }
}

```

## Example 3: Complex Production Build

```json
{
  "$schema": "https://camspec.org/schema/1.2.0/camspec.json",
  "version": "1.2.0",
  "manifest": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440005",
      "file": "precision_gear.stl",
      "format": "STL_ASCII",
      "name": "Precision Gear 1",
      "priority": 100,
      "quantity": 1,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
	        1, 0, 0, 
	        0, 1, 0, 
	        0, 0, 1
        ],
        "translation": [10, 0, 0]
      }
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440006",
      "file": "precision_gear.stl",
      "format": "STL_ASCII",
      "name": "Precision Gear 2",
      "priority": 100,
      "quantity": 1,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
	        1, 0, 0, 
	        0, 1, 0, 
	        0, 0, 1
        ],
        "translation": [-10, 0, 0]
      }
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440007",
      "file": "housing_base.stl",
      "format": "STL_ASCII",
      "name": "Housing Base",
      "priority": 90,
      "quantity": 1,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
	        1, 0, 0, 
	        0, 1, 0, 
	        0, 0, 1
        ],
        "translation": [0, 0, 0]
      }
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440008",
      "file": "filler_block.stl",
      "format": "STL_ASCII",
      "name": "Filler Block",
      "priority": 10,
      "quantity": 1,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
	        1, 0, 0, 
	        0, 1, 0, 
	        0, 0, 1
        ],
        "translation": [0, 0, 0]
      }
    }
  ],
  "constraints": [
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440005",
      "type": "FORBIDDEN_ORIENTATION",
      "value": {
        "normals": [
          [0, 0, 1], 
          [0, 1, 0]
          ],
        "tolerance": 5,
        "units": "DEG"
      }
    },
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440006",
      "type": "FORBIDDEN_ORIENTATION",
      "value": {
        "normals": [
          [0, 0, 1], 
          [0, 1, 0]
          ],
        "tolerance": 5,
        "units": "DEG"
      }
    }
  ],
  "globalConstraints": [
    {
      "type": "MIN_PART_DISTANCE",
      "value": {
        "distance": 3.0,
        "units": "MM"
      }
    }
  ],
  "optimization": {
    "strategy": "MINIMIZE_SUPPORT",
    "weight": 0.8
  }
}

```

## Example 4: Build Preparation and Custom Constraints

This example uses the constraints that version 1.2.0 added: HOLLOW, MAX_INSTANCES_PER_BUILD and custom constraints. It also has a LINEAR_TOLERANCE and a CIRCULARITY_TOLERANCE from version 1.1.0.

- The large housing is hollowed with a 3 mm wall, and at most 4 instances go into one build. The quantity is 10, so the instances go into at least 3 builds
- The small clip is put in a cage with a mesh distance of 5 mm, in nesting zone "Zone A"
- The bracket is hollowed with the default wall thickness of the CAM software, and is in nesting zone "Zone B"

```json
{
  "$schema": "https://camspec.org/schema/1.2.0/camspec.json",
  "version": "1.2.0",
  "manifest": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440010",
      "file": "large_housing.stl",
      "format": "STL_BINARY",
      "name": "Large Housing",
      "priority": 90,
      "quantity": 10,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
          1, 0, 0,
          0, 1, 0,
          0, 0, 1
        ],
        "translation": [0, 0, 0]
      }
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440011",
      "file": "small_clip.stl",
      "format": "STL_BINARY",
      "name": "Small Clip",
      "priority": 50,
      "quantity": 40,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
          1, 0, 0,
          0, 1, 0,
          0, 0, 1
        ],
        "translation": [0, 0, 0]
      }
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440012",
      "file": "bracket.step",
      "format": "STEP",
      "name": "Bracket",
      "priority": 75,
      "quantity": 6,
      "units": "MM",
      "referenceTransform": {
        "rotation": [
          1, 0, 0,
          0, 1, 0,
          0, 0, 1
        ],
        "translation": [0, 0, 0]
      }
    }
  ],
  "constraints": [
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440010",
      "type": "HOLLOW",
      "value": {
        "wallThickness": 3,
        "units": "MM"
      }
    },
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440010",
      "type": "MAX_INSTANCES_PER_BUILD",
      "value": {
        "count": 4
      }
    },
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440010",
      "type": "LINEAR_TOLERANCE",
      "value": {
        "name": "Flange thickness",
        "planes": [
          {
            "center": [0, 0, 0],
            "normal": [0, 0, -1],
            "xAxis": [1, 0, 0],
            "width": 20,
            "height": 8,
            "fitOrientation": true,
            "searchDistance": 0.5
          },
          {
            "center": [0, 0, 12.5],
            "normal": [0, 0, 1],
            "xAxis": [1, 0, 0],
            "width": 20,
            "height": 8,
            "fitOrientation": false,
            "searchDistance": 0.5
          }
        ],
        "measureDirection": [0, 0, 1],
        "nominal": 12.5,
        "upperDeviation": 0.1,
        "lowerDeviation": -0.05,
        "units": "MM"
      }
    },
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440010",
      "type": "CIRCULARITY_TOLERANCE",
      "value": {
        "name": "Bearing bore",
        "axis": {
          "point": [10, 20, 0],
          "direction": [0, 0, 1]
        },
        "radius": 11,
        "length": 10,
        "tolerance": 0.02,
        "fitOrientation": true,
        "searchDistance": 0.5,
        "units": "MM"
      }
    },
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440012",
      "type": "HOLLOW",
      "value": {}
    }
  ],
  "globalConstraints": [
    {
      "type": "MIN_PART_DISTANCE",
      "value": {
        "distance": 2.0,
        "units": "MM"
      }
    }
  ],
  "customConstraintDefinitions": [
    {
      "key": "cage",
      "name": "Cage",
      "valueType": "BOOLEAN"
    },
    {
      "key": "cageMeshDistance",
      "name": "Cage mesh distance",
      "valueType": "NUMBER",
      "units": "MM",
      "minimum": 0
    },
    {
      "key": "nestingZone",
      "name": "Nesting zone",
      "valueType": "STRING",
      "allowedValues": ["Zone A", "Zone B"]
    }
  ],
  "customConstraints": [
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440011",
      "key": "cage",
      "value": true
    },
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440011",
      "key": "cageMeshDistance",
      "value": 5
    },
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440011",
      "key": "nestingZone",
      "value": "Zone A"
    },
    {
      "manifestId": "550e8400-e29b-41d4-a716-446655440012",
      "key": "nestingZone",
      "value": "Zone B"
    }
  ],
  "optimization": {
    "strategy": "MAXIMIZE_DENSITY",
    "weight": 1.0
  }
}
```
