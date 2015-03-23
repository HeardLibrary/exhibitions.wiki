#Frequently Asked Questions on Creating Metadata

For process-oriented and local Vanderbilt cataloging decisions for the exhibitions program, please see the following. Send any other questions our way so that they may be added for the benefit of future curators. _FAQ's about VRA Core 4.0 at large can be found on the Visual Resources Association [website](http://core.vraweb.org/vracore_faq.html)_. 

1. **Question**: If I don't know the agent who created a given item, is there an authorized heading for "unknown" or "anonymous" that I should be using?
  * **Answer**: No, nothing unknown should ever be authorized. Just leave the field blank if an agent(s) cannot be determined. The agent element, like many VRA fields, is required only if applicable.
2. **Question**: Is there a preferred hierarchy for controlled vocabularies? Should I check LCSH before VIAF or ULAN, for instance? 
  * **Answer**: The exhibitions program prefers Library of Congress vocabularies as a first choice (i.e. LCNAF, LCSH). So check these first and stop there if what you are looking for is found. It is okay to use other vocabularies though, as long as you name the vocabulary and refid of the heading you opt to use.
3. **Question**: Do special characters or spaces count toward the 500 character limit on descriptions?
  * **Answer**: Yes, these count toward the limit.
4. **Question**: If I have multiple agents listed on a given item, how do I enter those into the CSS form in Oxygen? Only one agent field displays when I open it.
  * **Answer**: Switch from the "author" view in oXygen to the "text" view, which will display the XML. Within a given element (i.e. "AgentSet"), copy the sub-element you need more instances of, and paste it any number of times beneath its first occurrence. 
  * Example: copy the `<date>` element within `<dateSet>` and paste a second instance directly beneath it:
    * `<dateSet>`
      * `<date type="creation">`
        * `<earliestDate>1905</earliestDate>`
        * `<latestDate>1907</latestDate>`
      * `</date>`
      * `<date type="publication">`
        * `<earliestDate>1907</earliestDate>`
        * `<latestDate>1907</latestDate>`
      * `</date>`
    * `</dateSet>`
5. **Question**: What is the difference between "work" and "image"?
  * **Answer**: VRA Core has had several iterations, but 4.0 is built around three record types: Work, Image, and Collection. A Work is a unique event or object of cultural production (a building, a vase, a painting, a performance). An Image is the visual representation of the object or event, in part or in whole (a digital image of an artwork, a photograph of a building). In Core 4, a Work and an Image each have their own record. These records are related with the Relation attribute. The third record type, Collection, allows for collection-level cataloging of groups of materials such as groups of works or groups of images.
6. **Question**: What do I put in the "Image filename" field of the Image record if I have more than one scan (i.e. a recto and a verso of a photograph; multiple pages from a newspaper) for the same object? Do I put list each file name in the textbox and separate them with a semicolon or something?
  * **Answer**: If you have more than one image (front and back; multiple pages; etc.), repeat the image portion of the record however many times it is necessary by copying/pasting it within the "text" view (XML view) in oXygen. The Vanderbilt exhibitions rule to name XML files the same as their corresponding image file is somewhat broken in situations where multiple images correspond; in these cases, use as much of the root name as possible in XML file naming without getting into the image numbering (i.e. A, B, C). [See here for an an example](http://core.vraweb.org/examples/html/example007_full.html). Any questions, email Sara.
7. **Question**: Has Special Collections has made a decision regarding usage permissions for its scans made for the exhibition program? What do I record in the rights statement for the image portion of the record for each item? 
  * **Answer**: Yes, Special Collections has decided to retain copyright to all of its scans for the time being. Please select "copyrighted" as your attribute for the rights field of the image portion of each record, enter: "Copyright maintained by Vanderbilt University Special Collections"
8. **Question**: What about the repository or database that special collections scans go into? 
  * **Answer**: All digitized images representing items or artifacts owned by Vanderbilt will go into the _Vanderbilt University Photographic Archives_. Please include this as the repository name under the `<location>` element in the image portion of the record. It is not an authorized heading, and thus will not need a refid/controlled vocabulary.
9. **Question**: I have an item made by a pretty well known individual or company, but am unable to find them in a controlled vocabulary. What do I do next?
  * **Answer**: If you are pretty sure they have written or contributed to other published materials, email Sara to get help trying to find an authorized name for the individual. However, it is possible that there is no authorized name yet established for the given person/family/corporate body. If we have multiple items by this person, Sara may opt to create an authority record in LCNAF while editing your metadata. Sometimes, though, names are of local significance only, and we may choose to use them without establishing an nationally authorized heading. 
10. **Question**: I can't find RefIDs for genre/format terms from the Rare Book and Manuscript Section Genre Thesaurus (RBGENR).
  * **Answer**: Correct. There are no RefIDs established for terms from RBGENR. Do not worry about including a refid in your XML for these terms.