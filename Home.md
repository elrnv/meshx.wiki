Welcome to the `meshx` wiki!

Here we describe the goals, define the scope and the design the high-level API for `meshx`.


# Goals

What do we want `meshx` to achieve? What problems do we want to address?

- Efficient and convenient mesh IO
- Allow users to transfer as much mesh data as possible (as lossless as possible)
- Compatible with most common formats used throughout computer graphics, scientific computing and related fields
- Expose low-level APIs for flexibility


# Scope

What features do we consider to be in scope for `meshx` and what is definitely out of scope?

- Provide a simple and uniform high-level API for
  - importing and exporting mesh files
  - adding and removing mesh attributes
  - building blocks for implementing custom mesh types
  - support for serialization and deserialization
  - generic attribute promotion (e.g. transfer attribute between between vertices and faces of a triangle mesh)
    - this will enable mesh processing algorithms without knowledge of specific attribute types
    - simple generic algorithms are in scope
      - (e.g. merging and splitting into/from multiple components)
    - more sophisticated algorithms that require knowledge of specific attribute types are NOT in scope
      - (e.g. attribute transfer with specific averaging strategies)
- Re-export low-level APIs for dealing with specific formats
  - The implementation of format specific parsers and writers are NOT in scope
  - `meshx` is intended to depend on format specific libraries
- Common mesh topologies with convenient APIs optimized for IO, rather than processing
  - Triangle mesh
  - Tetrahedral mesh
  - Polygon mesh
  - Point cloud
  - Uniform volumetric grid
- Support mesh attributes with arbitrary types


# API Guidelines

Below we describe the general target for a high-level API and perhaps also identify the most important API features.

## I/O
TBD

## Mesh Topology
TBD

## Attributes
TBD
