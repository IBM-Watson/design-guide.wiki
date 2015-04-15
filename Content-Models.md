## Primary Content Types

These content types are the primary ones that get rendered into pages for the Design Library.

### Guideline

Guidance around a specific subject

**_Attributes_**

**Title**
  * Required
  * Total: 1
  * Type: short text

**Body**
  * Required
  * Total: 1
  * Type: long text

**Resources**
  * Optional
  * Total: 1
  * Type: icon and one or more link to webpages or link to download a file

 **Variables**
  * Optional
  * Total: Multiple
  * Type: Object

### Pattern

A reusable, customizable interface pieces to be used in creating Watson experiences

**_Attributes_**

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
  * Type: Object

## Secondary Content Types

These content types do not get rendered on their own, but are representative of structured content that can be added to the above content types via their `variables` attribute and used with their respective templating pattern.

### Value

Ideals central to understanding Watson

**_Attributes_**

**Title**
  * Required
  * Total: 1
  * Type: short text

**Description**
  * Required
  * Total: 1
  * Type: long text

### Example

A visual that further explains a point.

**_Attributes_**

**Title**
  * Required
  * Total: 1
  * Type: short text

**Visual Display**
  * Required
  * Total: 1
  * Type: absolute path to image/video

**Visual Alternative**
  * Optional
  * Total: 1
  * Type: short text

**Sentiment**
  * Optional
  * Total: 1
  * Type: One of [positive, negative]
	
**Description**
  * Optional
  * Total: 1
  * Type: short text

**_Usage_**

If multiple are passed in, they are treated as a comparison and should be displayed in a gridded fashion. If a single item is passed in, it should be treated as a stand-alone display. If visual alternative is available, should be used, otherwise fall back to title.

### Aside

A content related to the surrounding content but can be considered separate from that content

**_Attributes_**

**Description**
  * Required
  * Total: 1
  * Type: short text
  
### Block Quote

A section that is quoted from another source

**_Attributes_**

**Quote**
  * Required
  * Total: 1
  * Type: short text
      
**Citation**
  * Required
  * Total: 1
  * Type: short text
      
**Link to Source**
  * Optional
  * Total: 1
  * Type: link to source of quote

### Color Swatch

A specific color from the IBM Color Swatches and its meaning to Watson

**_Attributes_**

**Palette**
  * Required
  * Total: 1
  * Type: One of [blue, green, teal, purple, magenta, red, orange, yellow, gray, cool-gray, warm-gray, neutral-white, cool-white, warm-white, black, white]

**Tone**
  * Required
  * Total: 1
  * Type: One of [core, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

**Adjectives**
  * Optional
  * Total: Minimum of 1
  * Type: short text

### Detail

Deep dive into a specific

**_Attributes_**

**Description**
  * Optional
  * Total: 1
  * Type: long text

**Visual Display**
  * *Should include numbered callouts that can further explain what is being seen*
  * Required
  * Total: 1
  * Type: absolute path to image/video

**Callouts**
  * *Callouts from within the visual display, in the order they are numbered*
  * Required
  * Total: Minimum 1
  * Type: Object
    * **Title**
      - Required
      - Total: 1
      - Type: short text
    * **Description**
      - Required
      - Total: 1
      - Type: short text