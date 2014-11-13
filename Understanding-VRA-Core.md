The metadata schema used by the exhibits program is [VRA Core 4.0](http://www.loc.gov/standards/vracore/vra.xsd). 

Recommended controlled vocabularies for use within your XML records are listed under the Resources tab of the wiki. Descriptions of all elements are taken directly from [VRA Element Description](http://www.loc.gov/standards/vracore/VRA_Core4_Element_Description.pdf).

|Element |Req'd?|Description|Vocabs|Tag|Sub-elements|
|:------------|:--------|:----------|:----------|:-----|:---------|
|Title        |Y        |Title or identifying phrase given to a Work or an Image. For complex works or series the title may refer to a discrete component or unit within the larger entity or may identify only the larger entity itself. If no title is provided or clear, provide a reasonable one in brackets|    |`<titleSet>`|
|Agent        |Y         |The name(s) or other identifier(s) assigned to an individual(s), group(s), or corporate body/ies that has contributed to the design, creation, production, manufacture, or alteration of the work or image|ULAN, LCNAF, VIAF|`<agent>`|`<name>`, `<culture>`, `<date>`,`<role>`,`<attribution>`|
|Date         |Y         |Date or range of dates associated with the creation, design, production, presentation, performance, construction, or alteration, etc. of the work or image.Please use the [ISO-8601](http://www.cl.cam.ac.uk/~mgk25/iso-time.html)instructions on formatting dates.|         |`<dateSet>`|
|Work Type    |Y         |Term used to identify the type of media the image or work is displaying. |AAT, RBGENR|`<workType>`|   |
|Location     |N         |The geographic location and/or name of the repository, building, site, or other entity whose boundaries include the Work or Image.|TGN, LCSH|`<location>`|`<name>`, `<refid>`|
|Materials    |N         |.The substance of which a work or an image is composed (i.e. chalk, jute (fiber), corrugated cardboard).|AAT|`<materials>`|      |
|Technique    |N         |The production or manufacturing processes, techniques, and methods incorporated in the 
fabrication or alteration of the work or image.|AAT (processes)|`<technique>`|`< 


* **Cultural Context (Repeatable / Not required)**: The name of the culture, people (ethnonym), or adjectival form of a country name from which an item originates, or the cultural context with which the item has been associated. 

* **Style Period (Repeatable / Not required)**: A defined style, historical period, group, school, dynasty, movement, etc. whose characteristics are represented in the item (i.e. Baroque, Italian, Art-Deco)

* **Measurement (Repeatable /Not required)** – The physical size, shape, scale, dimensions, or format of the Work or Image. Dimensions may include such measurements as volume, weight, area or running time. For exhibits, we will list in order (as/if applicable): dimensions and extent.
  * Please spell out all abbreviations with the exception of: cm, in., sec., min.
  * Ex: 
    * (Video) 20 min., 13 sec.
    * (Manuscript) 59 x 28 cm; 1 page

* **Subjects (Repeatable / Not required)**: Terms or phrases that describe, identify, or interpret the item and what it depicts or expresses. Subjects can be people, places, or corporate bodies that the work is about or includes. They can also be topical. 
  * Recommended vocabularies:  [LCSH](http://authorities.loc.gov/), [TGM](http://www.loc.gov/pictures/collection/tgm/), or other.
  * Must have a _strong_ case not to have any subject headings. At least one (but often more are appropriate) is preferable.

* **Inscription (Repeatable / Not required)** - Free Text. All marks or written words added to the object at the time of production or in its subsequent history (i.e. signatures, dates, dedications, colophons, such as autographs or the stamps of silversmiths).

* **Description (Not repeatable / Not required)**– A free-text note about the Work, Collection, or Image, including comments, description, or interpretation, that gives additional information not recorded in other categories.
  * Ex: Martin Luther King, Jr. wrote a number of books before he was assassinated in 1968. _Why We Can’t Wait_ is a compelling story of why African Americans should rally for their rights and is a step by step description of the strategies of non-violence and how they were playing out in the Civil Rights Movement.
  * All descriptions should be be 300-500 _characters_ in length.

* **Rights (Not repeatable / Not required)** - Information about the copyright status and the rights holder for a work, collection, or image. This can also include any restraints on use, contact or licensing information or other intellectual property statements as may be desired.
  * Please be diligent about recording any information listed with regard to copyright on your image, or within the context of the collection it belongs to. 
  * If no information is provided, record: “copyright status unknown.”

* **Source (Repeatable / Not required)** – Free text. Displays the citation (i.e. location) of the original object (work record) and image (image record) to the patron – this field must always be populated in the event a patron would like to pursue further research of the assets.
  * Ex: a sculpture may be held at the Mus̕ee du Louvre (work record), while the image in question is held in the Frances Newman Thomson Collection, Vanderbilt University Special Collections (image record)
  * Also include catalog number/collection information (i.e. box number, folder number) when possible.