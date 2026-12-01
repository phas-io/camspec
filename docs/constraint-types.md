---
title: Constraint types
nav_order: 5
---

{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Individual Part Constraints

## FIXED_ORIENTATION

Specifies an exact orientation for a part using a 3x3 rotation matrix.

### Schema
```json
{
  "manifestId": "550e8400-e29b-41d4-a716-446655440000",
  "type": "FIXED_ORIENTATION",
  "value": {
    "rotation": [
      1, 0, 0, 
      0, 1, 0, 
      0, 0, 1
    ]
  }
}
```

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| rotation | array[9] | 3x3 rotation matrix in row-major order |

### Usage Notes
- The rotation matrix must be orthogonal
- Used when parts must maintain a specific orientation
- Common in parts with critical surfaces or features

### Example Use Cases
- Precision machined surfaces that must face upward
- Text or logos that must face a specific direction
- Parts with critical tolerances in specific orientations

---

## RANGE_ORIENTATION

Defines an allowed range of rotations around a specific axis, enabling controlled part orientation flexibility.

### Schema
```json
{
  "manifestId": "550e8400-e29b-41d4-a716-446655440000",
  "type": "RANGE_ORIENTATION",
  "value": {
    "axis": [0, 0, 1],
    "range": {
      "min": -45,
      "max": 45
    },
    "units": "DEG"
  }
}
```

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| axis | array[3] | Vector defining rotation axis [x, y, z] |
| range.min | number | Minimum allowed rotation angle (-180 to 180) |
| range.max | number | Maximum allowed rotation angle (-180 to 180) |
| units | string | Must be "DEG" or "RAD" |

### Usage Notes
- Axis vector must be normalized
- Min/max angles define the allowed rotation range around the axis
- Multiple RANGE_ORIENTATION constraints can be combined
- Range bounds are inclusive

### Example Use Cases
- Parts that can rotate within specific limits
- Cylindrical features with orientation flexibility
- Aesthetic components with limited variation allowed
- Support optimization with controlled freedom

---

## FORBIDDEN_ORIENTATION

Defines directions that cannot face downward, useful for avoiding support structures or maintaining surface quality.

### Schema
```json
{
  "manifestId": "550e8400-e29b-41d4-a716-446655440000",
  "type": "FORBIDDEN_ORIENTATION",
  "value": {
    "normals": [
      [0, 0, 1], 
      [0, 1, 0]
      ],
    "tolerance": 10,
    "units": "DEG"
  }
}
```

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| normals | array[array[3]] | Array of normal vectors that cannot point downward |
| tolerance | number | Allowed deviation in degrees (0-180) |
| units | string | Must be "DEG" or "RAD" |

### Usage Notes
- Normal vectors must be unit vectors
- Multiple normals can be specified
- Tolerance allows for some flexibility in orientation

### Example Use Cases
- Avoiding support structures on finished surfaces
- Protecting critical features from support removal
- Maintaining surface quality on visible faces

---

## FIXED_LOCATION

Sets an exact position for a part in the build volume.

### Schema
```json
{
  "manifestId": "550e8400-e29b-41d4-a716-446655440000",
  "type": "FIXED_LOCATION",
  "value": {
    "x": 0,
    "y": 0,
    "z": 0,
    "units": "MM"
  }
}
```

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| x | number | X-coordinate in build volume |
| y | number | Y-coordinate in build volume |
| z | number | Z-coordinate in build volume |
| units | string | Must be "MM", "CM", "IN" or "FT" |

### Usage Notes
- Coordinates are relative to build volume origin
- Used when exact positioning is critical
- Takes precedence over optimization strategies

### Example Use Cases
- Parts that must align with fixtures
- Multi-part assemblies with precise positioning
- Reference parts for calibration

---

## RANGE_LOCATION

Defines allowable position bounds for a part.

### Schema
```json
{
  "manifestId": "550e8400-e29b-41d4-a716-446655440000",
  "type": "RANGE_LOCATION",
  "value": {
    "bounds": {
      "x": {"min": 0, "max": 100},
      "y": {"min": 0, "max": 100},
      "z": {"min": 0, "max": 50}
    },
    "units": "MM"
  }
}
```

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| bounds.x | object | Min/max X-coordinates |
| bounds.y | object | Min/max Y-coordinates |
| bounds.z | object | Min/max Z-coordinates |
| units | string | Must be "MM", "CM", "IN" or "FT" |

### Usage Notes
- All coordinates are optional
- Allows flexible positioning within bounds
- Compatible with optimization strategies

### Example Use Cases
- Parts that must stay within specific build areas
- Height-restricted builds
- Thermal zone restrictions

---

# GD&T Tolerance Constraints

Added in version 1.1.0.

Tolerance constraints carry geometric dimensioning and tolerancing (GD&T) requirements for a feature of a part. They do not restrict where or how a part is placed. CAM software can use them to choose an orientation that keeps the toleranced features accurate, or to plan inspection.

All points, normals and directions use the coordinate frame of the model file, before the `referenceTransform` of the manifest entry is applied. All lengths use the `units` of the constraint value, which must be the same as the units of the manifest entry. A part can have many tolerance constraints, of one type or of both types.

## LINEAR_TOLERANCE

Specifies the allowed distance between 2 feature planes of a part, for example the thickness of a flange or the width of a slot.

### Schema
```json
{
  "manifestId": "550e8400-e29b-41d4-a716-446655440000",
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
}
```

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| name | string | Optional label, for example the drawing callout |
| planes[].center | array[3] | The center of the plane's rectangle, on the plane |
| planes[].normal | array[3] | Unit normal of the plane, pointing out of the material |
| planes[].xAxis | array[3] | Unit vector in the plane, perpendicular to `normal`: the direction of `width` |
| planes[].width | number | Size of the rectangle along `xAxis` (more than 0) |
| planes[].height | number | Size of the rectangle along `normal × xAxis` (more than 0) |
| planes[].fitOrientation | boolean | `true`: fit the orientation and the position of the plane. `false`: fit only the position |
| planes[].searchDistance | number | How far from its location in the model to search for the plane (more than 0) |
| measureDirection | array[3] | Optional unit vector to measure along. When absent, the normal of plane A |
| nominal | number | Nominal distance between the planes (0 or more) |
| upperDeviation | number | Signed upper deviation. The largest allowed distance is `nominal + upperDeviation` |
| lowerDeviation | number | Signed lower deviation. The smallest allowed distance is `nominal + lowerDeviation` |
| units | string | Must be "MM", "CM", "IN" or "FT" |

### Usage Notes
- `planes` has exactly 2 entries: plane A and plane B
- Each plane is a bounded rectangle, not an infinite plane. Fit each plane only to the points inside its rectangle, so that other surfaces near the same plane are not measured
- The distance is the distance between the center of plane A and the center of plane B, projected on the measure direction: `|(B.center − A.center) · m|`. `m` is `measureDirection`, or the normal of plane A when `measureDirection` is absent. Use the centers of the fitted planes
- Without `measureDirection`, the 2 planes are expected to be parallel. With it, the planes can be at an angle, or in the same plane (for example 2 rectangles side by side)
- `fitOrientation: false` keeps the orientation of the plane from the model and fits only its position. For small surfaces, a fitted orientation is not accurate; when both planes keep their orientation, they stay parallel
- `searchDistance` applies after the model is aligned to the scan. Too small, and a part with a large deviation has no match. Too large, and the fit can find another, larger surface nearby
- `normal`, `xAxis` and `measureDirection` are unit vectors. Vectors along an axis of the model frame let a consumer keep that axis exactly
- `lowerDeviation` must not be greater than `upperDeviation`

### Example Use Cases
- Wall, flange or rib thickness
- Slot and step widths
- Distances between mating faces
- A step height measured along an axis between 2 angled faces

---

## CIRCULARITY_TOLERANCE

Specifies a circularity (roundness) tolerance for a cylindrical feature, for example a bore or a shaft.

### Schema
```json
{
  "manifestId": "550e8400-e29b-41d4-a716-446655440000",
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
}
```

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| name | string | Optional label, for example the drawing callout |
| axis.point | array[3] | The start of the cylinder on the axis: the center of the opening of the feature |
| axis.direction | array[3] | Unit direction of the axis, from the opening into the feature |
| radius | number | Nominal radius of the feature (more than 0) |
| length | number | Length of the cylinder from `axis.point` along `axis.direction` (more than 0) |
| tolerance | number | Width of the tolerance zone (more than 0) |
| fitOrientation | boolean | `true`: fit the orientation and the position of the axis. `false`: fit only the position |
| searchDistance | number | How far from its location in the model to search for the cylinder (more than 0) |
| units | string | Must be "MM", "CM", "IN" or "FT" |

### Usage Notes
- The tolerance zone is the radial space between 2 concentric circles, in each cross-section perpendicular to the axis
- The axis and the radius identify the feature. They do not set a size tolerance
- The cylinder starts at the opening, because a scan sees the surface of a hole best there. Inside a small hole, the points thin out after a few millimeters
- Fit the cylinder only to the points between `axis.point` and `axis.point + length · axis.direction`
- `fitOrientation` and `searchDistance` work as for the planes of LINEAR_TOLERANCE
- The direction vector must be a unit vector

### Example Use Cases
- Bores for bearings and bushings
- Shafts and pins
- Round sealing surfaces

---

# Build Preparation Constraints

Added in version 1.2.0.

Build preparation constraints tell CAM software how to prepare a part for the build. They do not restrict where or how a part is placed, except where this section says so.

## HOLLOW

Specifies that the part must be hollowed before it is built.

### Schema
```json
{
  "manifestId": "550e8400-e29b-41d4-a716-446655440000",
  "type": "HOLLOW",
  "value": {
    "wallThickness": 3,
    "units": "MM"
  }
}
```

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| wallThickness | number | Optional wall thickness of the hollowed part (more than 0) |
| units | string | Must be "MM", "CM", "IN" or "FT". Required when `wallThickness` is given |

### Usage Notes
- If `wallThickness` is not given, the CAM software uses its own default wall thickness
- The value has no other properties. An empty value `{}` is valid
- A part has at most 1 HOLLOW constraint

### Example Use Cases
- Large parts where solid material costs too much
- Parts where a lighter weight is necessary

---

## MAX_INSTANCES_PER_BUILD

Specifies the largest number of instances of a part in one build.

### Schema
```json
{
  "manifestId": "550e8400-e29b-41d4-a716-446655440000",
  "type": "MAX_INSTANCES_PER_BUILD",
  "value": {
    "count": 5
  }
}
```

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| count | integer | The largest number of instances of this manifest entry in one build (1 or more) |

### Usage Notes
- The limit applies to the instances of this manifest entry only. Other parts in the same build do not count
- If `quantity` in the manifest entry is more than `count`, the instances go into more than 1 build
- A part has at most 1 MAX_INSTANCES_PER_BUILD constraint

### Example Use Cases
- Spread the risk of a failed build over more than 1 build
- Limit the number of identical parts for traceability

---

# Custom Constraints

Added in version 1.2.0.

Custom constraints carry manufacturer-specific instructions that no standard constraint type covers. CAMSPEC defines their shape, not their meaning. The meaning of a key belongs to the manufacturer that defines it, and the manufacturer's own CAM scripts read it.

A custom constraint has 2 parts:

1. A definition in `customConstraintDefinitions`. It gives the key, the type of the value and, for numbers, the units
2. A value in `customConstraints`. It sets the value of the key on 1 manifest entry

## Definitions

### Schema
```json
{
  "customConstraintDefinitions": [
    { "key": "cage", "name": "Cage", "valueType": "BOOLEAN" },
    { "key": "cageMeshDistance", "name": "Cage mesh distance", "valueType": "NUMBER", "units": "MM", "minimum": 0 },
    { "key": "maxPartsPerCage", "name": "Max parts per cage", "valueType": "INTEGER", "minimum": 1 },
    { "key": "nestingZone", "name": "Nesting zone", "valueType": "STRING", "allowedValues": ["Zone A", "Zone B"] }
  ]
}
```

### Properties

| Property | Type | Required | Description |
|:---------|:-----|:---------|:------------|
| key | string | Yes | Machine-readable key. It starts with a letter and contains only letters, digits, `_`, `.` and `-`. Unique in the file |
| name | string | No | Human-readable label |
| description | string | No | Description of the key |
| valueType | string | Yes | Must be "BOOLEAN", "INTEGER", "NUMBER" or "STRING" |
| units | string | No | Units of the value: "MM", "CM", "IN", "FT", "DEG" or "RAD". Only for INTEGER and NUMBER |
| minimum | number | No | Smallest allowed value. Only for INTEGER and NUMBER |
| maximum | number | No | Largest allowed value. Only for INTEGER and NUMBER |
| allowedValues | array[string] | No | The allowed values. Only for STRING |

## Values

### Schema
```json
{
  "customConstraints": [
    { "manifestId": "550e8400-e29b-41d4-a716-446655440000", "key": "cage", "value": true },
    { "manifestId": "550e8400-e29b-41d4-a716-446655440000", "key": "cageMeshDistance", "value": 5 },
    { "manifestId": "550e8400-e29b-41d4-a716-446655440000", "key": "nestingZone", "value": "Zone A" }
  ]
}
```

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| manifestId | string | The manifest entry that the value applies to |
| key | string | A key from `customConstraintDefinitions` |
| value | boolean, number or string | Must match the `valueType` of the definition of the key |

### Usage Notes
- A manifest entry has at most 1 value for each key
- A value of an INTEGER key is a whole number
- The units of the definition apply to every value of the key
- Use a standard constraint type where one exists. For example, use HOLLOW, not a custom "hollowing" key
- CAM software that does not know a key ignores it

### Example Use Cases
- Machine-specific settings, for example a named nesting zone
- Process settings of the manufacturer, for example a sinterbox (cage)
