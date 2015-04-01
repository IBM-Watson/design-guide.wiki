# Content Models

## Value

Ideals central to understanding Watson

### Attributes

**Title**
  * Required
  * Total: 1
  * Type: short text

**Description**
  * Required
  * Total: 1
  * Type: long text

**Example**
  * Optional
  * Total: 1
  * Type: absolute path to image/video

## Principle

Actionable conventions for designing for Watson

### Attributes

**Title**
  * Required
  * Total: 1
  * Type: short text

**Description**
  * Required
  * Total: 1
  * Type: long text

**Callout Text**
  * Required
  * Total: 1
  * Type: short text

**Insights**
  * Required
  * Total: Minimum 1
  * Type: long text

**Example**
  * Optional
  * Total: 1
  * Type: absolute path to image/video

## Guideline

Guidance around a specific subject

### Attributes

**Title**
  * Required
  * Total: 1
  * Type: short text

**Description**
  * Required
  * Total: 1
  * Type: long text (or, relative reference to external markdown file)

**Callout Text**
  * Required
  * Total: 1
  * Type: short text

**Section**
  * Required
  * Total: Minimum 1
  * Type: long text (or, relative reference to external markdown file)

## Pattern

A reusable, customizable interface pieces to be used in creating Watson experiences

### Attributes

**Title**
  * Required
  * Total: 1
  * Type: short text

**Short Description**
  * Required
  * Total: 1
  * Type: long text

**Long Description**
  * Required
  * Total: 1
  * Type: long text (`README.md` file)

**Application Methods**
  * Required
  * Total: Minimum 1
  * Type: object
    * **Code**
      * Required
      * Total: 1
      * Type: short text
    * **Description**
      * Required
      * Total: 1
      * type: short text

**Source Code**
  * Required
  * Total: 1
  * Type: code (`{{pattern}}.html`)

**Variables**
  * Optional
  * Total: Multiple
  * Type: variable (dependent on needs of pattern)