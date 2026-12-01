---
title: Implementation notes
nav_order: 3
---

# Implementation notes

### Coordinate System

- Right-handed coordinate system
- Units in millimeters unless otherwise specified
- Angles in degrees unless otherwise specified

### Priority Levels

- 0-24: Low priority (easily discarded if space constrained)
- 25-74: Normal priority
- 75-99: High priority
- 100: Critical (must be included)

## Validation Requirements

Implementations MUST:

1. Validate the JSON schema
2. Verify all referenced files exist in models directory
3. Validate all transformation matrices are valid
4. Verify all normal and direction vectors are unit vectors
5. Check for UUID uniqueness in manifest
6. Validate all units are consistent
7. Verify all referenced manifestIds exist
8. Check that each key in `customConstraintDefinitions` is unique
9. Verify each key in `customConstraints` has a definition in `customConstraintDefinitions`
10. Verify each custom constraint value matches the `valueType`, `minimum`, `maximum` and `allowedValues` of its definition

## Processing Requirements

Implementations MUST:

1. Apply referenceTransform before applying any constraints
2. Process constraints in order of priority
3. Respect all FORBIDDEN_ORIENTATION constraints
4. Maintain minimum part distances
5. Apply optimization strategy if possible
6. Keep every LINEAR_TOLERANCE and CIRCULARITY_TOLERANCE constraint with its part. These constraints do not restrict placement
7. Hollow each part that has a HOLLOW constraint, or keep the constraint with the part if the software cannot hollow
8. Put no more than `count` instances of a part with a MAX_INSTANCES_PER_BUILD constraint into one build

Implementations MAY ignore custom constraints. An implementation MUST NOT fail because of a custom constraint key that it does not know.

## Extensibility

- Future versions will maintain backward compatibility
- New constraint types may be added in future versions
- Manufacturer-specific constraints go in `customConstraints`, with a definition in `customConstraintDefinitions`

## Versions

- 1.2.0: adds the build preparation constraints HOLLOW and MAX_INSTANCES_PER_BUILD, and custom constraints (`customConstraintDefinitions` and `customConstraints`). A valid 1.1.0 file is also a valid 1.2.0 file
- 1.1.0: adds the GD&T tolerance constraints LINEAR_TOLERANCE and CIRCULARITY_TOLERANCE. A valid 1.0.0 file is also a valid 1.1.0 file
- 1.0.0: first version