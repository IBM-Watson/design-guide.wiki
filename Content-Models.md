## Primary Content Types

These content types are the primary ones that get rendered into pages for the Design Library.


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



## Example
A visual that further explains a point

### Attributes

**Example Image**
  * Required
  * Total: 1
  * Type: absolute path to image/video
	
**Example Caption Title**
  * Optional
  * Total: 1
  * Type: short text

**Example Caption Icon**
  * Optional
  * Total: 1
  * Type: absolute path to image
	
**Example Caption**
  * Required
  * Total: 1
  * Type: short text


## Aside
A short statement supporting the contet

###Attributes

**Description**
  * Required
  * Total: 1
  * Type: short text


## Inline Code Snippet
Supporting code that can easily be copied

###Attributes

**Description**
  * Required
  * Total: 1
  * Type: code
  
  
## Block Quote
Supporting quote that is displayed prominently on the page

###Attributes

**Quote**
  * Required
  * Total: 1
  * Type: short text
      
**Name**
  * Required
  * Total: 1
  * Type: short text
      
**Link**
  * Optional
  * Total: 1
  * Type: link to source of quote

##Color Swatch
A block of color that also displays the relevant HEX, Sass, and RGB values

###Attributes

**Name**
  * Required
  * Total: 1
  * Type: short text

**Adjectives**
  * Required
  * Total: 2
  * Type: short text

**HEX Value**
  * Required
  * Total: 1
  * Type: short text

**Sass Variable**
  * Required
  * Total: 1
  * Type: short text

**RGB Value**
  * Required
  * Total: 1
  * Type: short text

      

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
  * Type: relative reference to external markdown file

**Resources**
  * Optional
  * Total: 1
  * Type: icon and one or more link to webpages or link to download a file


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