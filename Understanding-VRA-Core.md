The metadata schema used by the exhibits program is [VRA Core 4.0](http://www.loc.gov/standards/vracore/vra.xsd). 

_Most, if not all elements below, are capable of holding further sub-elements in the XML schema. While these are not required, they are highly encouraged!_ Only top-level fields are explicitly required. 

Recommended controlled vocabularies for use within your XML records are listed beneath the fields they apply to. Descriptions of these are taken directly from [VRA Element Description](http://www.loc.gov/standards/vracore/VRA_Core4_Element_Description.pdf).


* **Title (Required / Repeatable)** – The title or identifying phrase given to a Work or an Image. For complex works or series the title may refer to a discrete component or unit within the larger entity (a print from a series, a panel from a fresco cycle, a building within a temple complex) or may identify only the larger entity itself. 
  * This field is required. If no title is provided or clear, provide a reasonable one in brackets (which designates that the title is not taken from the piece).
  * Can be repeated if appropriate alternate titles will add to access.
* **Agent (Required / Repeatable)**– The names, appellations, or other identifiers assigned to an individual(s), group(s), or corporate body/ies that has contributed to the design, creation, production, manufacture, or alteration of the work or image. This could be the author of a book, magazine or newspaper article, screenwriter, composer – the person(s) responsible for the creation of the object in the image. 
  * Carries a type: personal, corporate body, 
  * Cite the vocabulary and record number for that name _if found_
    * Recommended vocabularies: [LCNAF](http://authorities.loc.gov/), [ULAN](http://www.getty.edu/research/tools/vocabularies/ulan/index.html), [VIAF](http://viaf.org/)
  * _Email Sara if you cannot find an authorized heading that you need to use. She may need to create one._

* **Date (Repeatable / Required)** – Date or range of dates associated with the creation, design, production, presentation, performance, construction, or alteration, etc. of the work or image. If the image is of a flyer or bumper sticker, the date (year) the object in the image was published is used.
  * It is possible to have multiple dates (i.e. date of creation, date of destruction, date of restoration, etc.)
  * Please the [ISO-8601](http://www.cl.cam.ac.uk/~mgk25/iso-time.html)instructions on formatting dates.

* **Materials (Repeatable / Not required)**:  Types of known substances that make up your item (i.e. newsprint, leather, silver-gelatin, handmade paper, wood, etc.) - do NOT guess if unknown.
  * Recommended vocabularies: [AAT](http://www.getty.edu/research/tools/vocabularies/aat/), [RBMS Vocabularies](http://www.rbms.info/committees/bibliographic_standards/controlled_vocabularies/index.shtml)

* Technique (Repeatable / Not required): Applicable more for photographic or artistic styles, embroidery, and styles of craft.

* **Work Type (Repeatable / Required)**– used to identify the type of media the image is displaying,
  * Recommended vocabulary: [AAT](http://www.getty.edu/research/tools/vocabularies/aat/), [RBMS Vocabularies](http://www.rbms.info/committees/bibliographic_standards/controlled_vocabularies/index.shtml)
  * Be as specific as possible **if the information is known** (for example, “lithograph” rather than “print”), but only if you are sure. If unknown, be broad/generic with at least one term (i.e. "photograph," "book"). 

* **Culture (Repeatable / Not required)**: The name of the culture, people (ethnonym), or adjectival form of a country name from which an item originates, or the cultural context with which the item has been associated. 
  * Style Period: A defined style, historical period, group, school, dynasty, movement, etc. whose characteristics are represented in the item (i.e. Baroque, Italian, Art-Deco)

* **Location (Repeatable / Not required)**: The geographic location and/or name of the repository, building, site, or other entity where the item is held. 
  * Ex: Haines Rosenwald School building located in Davidson County (Tenn.); photograph from the Samuel L. Smith Collection, Vanderbilt Special Collections and University Archives
  * If there is more than one location listed, please designate the type of location that each represents (i.e. place of publication; place of creation; place of residence) in subfield tags

* **Measure (Repeatable /Required)** – The physical size, shape, scale, dimensions, or format of the Work or Image. Dimensions may include such measurements as volume, weight, area or running time. For exhibits, we will list in order (as/if applicable): dimensions and extent.
  * Please spell out all abbreviations with the exception of: cm, in., sec., min.
  * Ex: 
    * (Video) 20 min., 13 sec.
    * (Manuscript) 59 x 28 cm; 1 page

* **Subjects (Repeatable / Required)**: Terms or phrases that describe, identify, or interpret the item and what it depicts or expresses. Subjects can be people, places, or corporate bodies that the work is about or includes. They can also be topical. 
  * Recommended vocabularies:  [LCSH](http://authorities.loc.gov/), [TGM](http://www.loc.gov/pictures/collection/tgm/), or other.
  * Must have a _strong_ case not to have any subject headings. At least one (but often more are appropriate) is preferable. 
  * _Email Sara if you cannot find an authorized heading that you need to use. One may need to be created._

* **Inscription (Repeatable / Not required)** - Free Text. All marks or written words added to the object at the time of production or in its subsequent history (i.e. signatures, dates, dedications, texts, and colophons, as well as marks, such as the stamps of silversmiths).
  * Ex: Autographed by Dilbert Mann.
  * Ex: Inscribed to Doreen Davie by the author.
  * Ex: “In memory of Kathy Whittaker”—Colophon.

* **Description (Not repeatable / Required)**– A free-text note about the Work, Collection, or Image, including comments, description, or interpretation, that gives additional information not recorded in other categories.
  * Ex: Martin Luther King, Jr. wrote a number of books before he was assassinated in 1968. _Why We Can’t Wait_ is a compelling story of why African Americans should rally for their rights and is a step by step description of the strategies of non-violence and how they were playing out in the Civil Rights Movement.
  * All descriptions should be be 300-500 _characters_ in length.

* **Rights (Required)** - Information about the copyright status and the rights holder for a work, collection, or image. This can also include any restraints on use, contact or licensing information or other intellectual property statements as may be desired.
  * Please be diligent about recording any information listed with regard to copyright on your image, or within the context of the collection it belongs to. 
  * If no information is provided, record: “copyright status unknown.”

* **Source (Required)** – Free text. Displays the citation (i.e. location) of the original object to the patron – this field must always be populated in the event a patron would like to pursue further research of the assets. This information will aid them on their search, and keep provenance history intact. It is typically abbreviated due to the short character limits. 
  * Ex: Frances Newman Thomson Collection Vanderbilt University Special Collections; Mus̕ee du Louvre
  * Also include catalog number/collection information (i.e. box number, folder number) when possible.