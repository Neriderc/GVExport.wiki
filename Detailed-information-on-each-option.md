This page lists detailed information on the options available in GVExport. Most of the content in this page is now available directly in GVExport, by clicking the ℹ️ style buttons or opening the help panel on the right.

NOTE: This wiki may (or may not) reflect recent changes. Some functionality described might not yet be released, and some new functionality might not yet be described here.

## People to be included

This section lets you choose what information you would like displayed in the output. Note that if you have anything in the webtrees clippings cart, you will be given the option to use these instead of the options in this section.

### Include anyone related to

This is our starting point. Choose a person to base the diagram around. You might choose yourself.

You can choose as many starting individuals as you wish. A tree will be created for each starting individual based on the settings, then the trees are merged to create one tree for the diagram.

Click the X to remove a record from the list. If two or more records are listed, a "Clear all" option will appear to allow you to remove all records.

You can also click on an individual in this list to have the diagram in the browser scroll to that person.

When you next come to the page, the default individual or the last individual you were looking at in webtrees will be loaded. If there was just one saved individual then it will be replaced with the individual provided by webtrees on coming to the page. If there were multiple in the list, then the individual provided by webtrees will be added to the list (if not already in it). So be sure to double check you are only including individuals you are looking for when first loading the page.

### Include ancestors

Tick this option to include ancestors of your starting person(s) and anyone in the tree.

#### Max levels

The number of generations of ancestors to include. For example, if you chose yourself as your starting person, you may want the diagram to include relatives back to your great grandparents. In this case, you would type 3 in this box, to include your parents' generation, your grandparents' generation, and your great grandparents' generation.

### Include

This section lets you decide what type of relatives to include when generating the diagram.

#### Siblings

Include brothers and sisters of anyone in the tree.

#### All relations

Include cousins, nieces, nephews, and their descendants when generating the tree. Requires "Siblings" to be selected.

#### Partners (previously called Spouses)

Include the husbands, wives, and partners of those in the tree even if they aren't blood-relatives. There is another option "Mark not blood-related people with different color" that allows these people to be marked in a different colour.

#### Anyone

Follow all links regardless of whether the person is related. In practice, this generally means that the family of non-relatives (i.e. spouses) are included in the tree.

Use this option to include all records of the selected generations. Note that only records with a link are included, so you may need to include more ancestor generations (or more starting individuals) to get all your records to show.

### Include descendants

Whether to include children, grandchildren, etc of people listed in the tree.

#### Max levels

The number of generations of descendants to include. For example, if you chose yourself as your starting person, you may want the diagram to include descendants down to your great grandchildren. In this case, you would type 3 in this box, to include your children and others of their generation, your grandchildren, and your great grandchildren's generation.

### Advanced settings

This section has some additional settings, and can be accessed by selecting the option to "Toggle advanced settings".

#### XREFs of included individuals

This is a list of XREFs that represents the records listed in the "Include anyone related to" section. You may edit this box and click the refresh button in order to load your list of XREFs into the selection list.

#### Stop processing on

If the module reaches one of these people, don't grow the tree from here. For example, if you chose yourself as the starting point, you might want to include all of your blood relatives except your mother's side of the family. Add your mother as a person to "Stop processing on". The tree will still include your mother, but it won't include her parents, siblings, etc.

Choose a person in the top box, and they will be added to the list. Their XREF will also be included in the bottom box (which can be edited directly if needed). 

#### Mark not blood-related people with different color

Where spouses are included and are not blood-related to anyone in the "Include anyone related to" field, if this option is selected they will be highlighted in a much duller colour than the standard blue/pink for relatives.

Note that when this option is selected, and non-relatives are found in the selected records, then a full tree scan is performed to identify if an individual is related by a more distant link (see next option).

#### Ignore unseen links to speed up relative check

This option is only available when the previous option is selected. When the option to display non-relatives in a different colour is selected, normally a scan is performed starting from the starting individuals and branching to all relatives regardless of display settings. This ensures that if a person is related via a link not displayed, they will still show as related.

Enabling this option can greatly speed up the generation of the diagram on larger trees, but may reduce accuracy of the colouring of non-relatives.

#### Treatment of source individuals

When you open GVExport, webtrees provides the record of an individual to the chart. This setting dictates what GVExport should do with this individual.

The options behave as follows:
- Default - if there is only one record in the starting individuals list, it will be overwritten. Otherwise, the new individual will be added to the list.
- Add to list - The individual is always added to the list of starting individuals.
- Don't add to list - Ignore the individual.
- Overwrite - Clear the list of starting individuals and only add the new individual to the list.

##### ## Individual record

The individual provided is decided by webtrees. If you select GVExport while on the page of an individual, this individual is provided to GVExport. When you come from another page, if the tree has a default individual this person is provided, otherwise the first individual in the tree is provided.

## Appearance

This section lets you choose the output style.

### Graph direction

There are two display options here:
* Left to right - The default option, columns of generations are created with the older generations to the left and younger to the right.
* Top to bottom - Rows of generations are created, with the older generations at the top and the younger at the bottom.

### Diagram type

The options here are:
* Simple - A box per person, coloured based on sex. No photos allowed.
* Decorated - A more refined box, which also allows photos to be included.
* Combined - Each couple is one box instead of one per person. Also allows photos.

### Advanced settings

This section has some additional settings, and can be accessed by selecting the option to "Toggle advanced settings".

#### Add photos

Whether to display the photo from the individual's page in the tree. This is only supported for Decorated and Combined diagram types.

#### Add URL to individuals and families

For SVG (and by extension PDF) output, links can be included. This way you can click on the person in the diagram to be taken to their webtrees page.

#### Abbreviated names

There are several options to shorten the names of individuals displayed:

##### Full name

The default option, this shows the primary name and any nick name. This option currently is the only one where the preferred name is underlined, and is the only one to show nick names (in "quotes").

##### Given and surnames

Like the full name, but without nick names.

##### Given names

Just the given names are displayed.

##### First given names only

Just the first word of the name in the given names field.

##### Surnames

Just the surnames are displayed.

##### Initials only

This displays initials only, for example "JFK".

##### Given name initials and Surname

This shows initials for the first and second given name, as well as the full surname. For example: "J.F. Kennedy"

##### Don't show names

No names are shown. If birth and death details are disabled then it is possible to show only photos or even just coloured boxes.

#### Abbreviated place names

There are several options to shorten place names (for place of birth, place of marriage, place of death).

##### Full place name

The place name is printed in full.

##### City and Country

The first and last section of the place name is used, using commas to split the sections. For example:
`London, England, United Kingdom`

Would be shortened to:
`London, United Kingdom`

##### City and 2 Letter ISO Country Code

The first and last section of the place name is used, using commas to split the sections. The country is then converted to the ISO3166-1-Alpha-2 country code. The CLDR display name is used for matching. The data comes from https://www.datahub.io/core/country-codes but has been modified as for example the original CLDR name for the United Kingdom is "UK", and the original CLDR name for the United States is "US". Matching against these countries for the purposes of abbreviation is therefore pointless. So changes have been made to make this work better. Please [open an issue](https://github.com/Neriderc/GVExport/issues/new/choose) if you find a country is not abbreviating correctly.

For example:
`Calgary, Alberta, Canada`

Would be shortened to:
`Calgary, CA`

##### City and 3 Letter ISO Country Code

The first and last section of the place name is used, using commas to split the sections. The country is then converted to the ISO3166-1-Alpha-3 country code. The CLDR display name is used for matching. The data comes from https://www.datahub.io/core/country-codes but has been modified as for example the original CLDR name for the United Kingdom is "UK", and the original CLDR name for the United States is "US". Matching against these countries for the purposes of abbreviation is therefore pointless. So changes have been made to make this work better. Please [open an issue](https://github.com/Neriderc/GVExport/issues/new/choose) if you find a country is not abbreviating correctly.

As an example:
`Calgary, Alberta, Canada`

Would be shortened to:
`Calgary, CAN`

#### Show Individual XREF

Whether to include the webtrees Person XREF identifier in the output.

#### Show Birth Date

Whether to include the birth date in the output.

##### Year

Just show the year of birth.

##### Full date

Show the full date of birth.

#### Show Birth Place

Whether to show the place of birth in the output.

#### Show Death Date

Whether to show the death date in the output.

##### Year

Just show the year of death.

##### Full date

Show the full date of death.

#### Show Death Place

Whether to show the place of death in the output.

#### Show Family XREF

Whether to include the webtrees Family XREF identifier in the output.

#### Show Marriage Date

Whether to show the date of marriage in the output.

##### Year

Just show the year of marriage.

##### Full date

Show the full date of marriage.
 
#### Show Marriage Place

Whether to show the place of marriage in the output.

#### Number of iterations (removed)

This option has been removed from the user interface of the module, but can be set in the config.php file or the control panel settings, where it is referred to as the MCLIMIT. It relates to Graphviz's attempts to minimise the number of crossings on the graph. See [the Graphviz documentation](https://graphviz.org/docs/attrs/mclimit/) for more information. Testing does not show a meaningful difference when used in GVExport (except with very large numbers, 1,000 or more, which can be very slow), which is why this has been removed from the user interface. 

#### DPI

For output such as JPG and PNG, this setting will product higher quality output when it is larger, but will also increase the file size. Smaller values will produce smaller files, but the quality will be worse and if the value is too low you may not be able to read text.

#### Space

These options affect the distance between nodes on the diagram.

##### Between generations

How close you want generations on the output. For example, for left to right output, smaller numbers will bring the columns of individuals closer together, while larger numbers would push them further apart.

#### Between individuals on the same level

How close you want the individuals of the same generation on the output. For example, for left to right output, smaller numbers will mean less space vertically between the boxes, while larger numbers would push them further apart.

#### Font
This section lets you configure the typeface and colour of text.

##### Typeface
This list lets you pick from a number of known [websafe](https://www.w3schools.com/cssref/css_websafe_fonts.asp) font typefaces. They must be installed on the system or a fallback typeface will be used. These options are known to be installed on almost all systems and that is why they have been chosen.

##### Font size for names

Set the font point size for the names of individuals. In Simple mode this is ignored as all text uses the details font size.

##### Font size for details

This changes the font point size for all text except for names. For example, the date and place of marriage, and the date and place of birth and death. In simple mode this is also used for the font size of names.

##### Font colour for names
This changes the colour of the font for names. In the simple mode, this sets the font for all text in an individual record's box. Note that the colour picker is provided by your browser, and is handled differently depending on which browser you are using.

##### Font colour for details
This changes the colour of the font of all text except for names, for example, the date and place of marriage, and the date and place of birth and death. In the simple mode, this sets the font for the details in the family record (marriage date and place) as the same font is used for the whole individual record (the font colour for names). Note that the colour picker is provided by your browser, and is handled differently depending on which browser you are using.

#### Relationship arrows

This section lets you customise the arrows that link records together.

##### Arrow colour

This is the main colour for arrows. This is used for all arrows if the next option is disabled, otherwise it is used for arrows from a spouse to the family record.

##### Show blood relationship in a different colour
If this option is selected, the relationship arrows between a family record and children will use different colours depending on if the relationship is by birth, or a different type of relationship (e.g. adoption). If this is disabled, all relationship arrows use the above default colour.

###### Related by birth
If the above option is enabled, this sets the colour of arrows from a family record to a child that is related by birth.

###### Related other than by birth
If the above option is enabled, this sets the colour of arrows from a family record to a child that is not related by birth (e.g. foster or adopted).

#### Tile colours

This section allows you to change the colours of the different parts of the tiles shown for each individual. Click the coloured box to change the colour. This uses your browser's colour picker, so will look different depending on what browser you are using.

#### Other colours

This section allows you to change colours associated with the diagram that are not part of the individual tile above. Click the coloured box to change the colour. This uses your browser's colour picker, so will look different depending on what browser you are using.

## File settings

This section has options related to the output diagram (other than appearance) and saving settings.

### Output file type

The output type you want. This is ignored when rendering in the browser, it is only used when you download a file. 
File types SVG, PNG, JPEG, and PDF can downloaded, in addition to the Graphviz DOT format.

You should consider [installing Graphviz on the server](https://github.com/Neriderc/GVExport/wiki/Installation-of-Graphviz). See that page for some benefits of installation (requires access to install software on the server).

### Auto-update
If selected, the browser rendered diagram will automatically update when any option is changed. This will also hide the "Update" button.

### Save settings

Here you are able to save the chosen settings within GVExport. The settings are only accessible within the same user and tree. Click a settings record to load it.

For example, you may have many diagrams you create from your tree. You may want to save the settings used for each diagram so that in future you can regenerate the diagram to include any new information.

If you click the ellipsis on a record, you will see several options.

- Delete - remove these settings
- Download - download a file holding the settings, which can be loaded at a later date.
- Copy link - if logged in, this allows you to share the settings with others by creating a URL to share with them, which is copied to the clipboard of your device.
- Revoke link - if a sharing link has been created, this will show to allow you to revoke the link, so it can no longer be accessed.
- Add to My favourites - If logged in, this will create a sharing link and add this to the webtrees favourites on your "My page" page.
- Add to Tree favourites - If logged in as a tree manager, this will create a sharing link and add this to the webtrees favourites on the tree home page.

When logged out, only the Delete and Download options will be available.

The "Show saved diagrams panel" option adds a new section to the settings that makes the saved settings available as a dropdown list. You may wish to use webtree's ability for an administrator to "Masquerade as user" to set up some settings for another user, then enable this option, so they can easily choose different prepared diagrams without needed to delve into the advanced settings.

### Settings file

If you have saved settings to a file, using the menu on the above saved settings, you can load the settings from the file here.

## Debug

This section is only visible if enabled in the debug settings. It has some settings to help developers solve problems with the module.

### Enable debug mode

If enabled, information related to compiling the DOT file is output to a debug log, which can be accessed by clicking the button 'View debug log'.

### Use Graphviz on server

This option allows you to not use the server-side Graphviz even if it's installed on the server.

## Submission buttons

### Update

This button displays or updates the diagram in the browser. If will not be shown if the "Auto-update" option is selected.

Note that you can click the X to close the side panel if it is in the way.

With the diagram in the browser, you can click and drag to move around, and scroll to zoom in and out.

### Download

This button will download a file in the format chosen in the "Output file type" setting. If you have [Graphviz installed on the server](https://github.com/Neriderc/GVExport/wiki/Installation-of-Graphviz), many options are available. If Graphviz is not installed, version 2.1.9 and later allow you to download SVG, PNG, and JPEG in addition to the Graphviz DOT format. 

If you don't have access to install Graphviz on your server, see [this post](https://www.webtrees.net/index.php/en/forum/4-customising/35801-display-complex-all-in-on-tree-with-gvexport?start=20#93222) that describes using the DOT file along with some Windows software to create output files.

### Reset

Clicking this with change all settings to their defaults and reload the page.

### Help

Clicking this will show some information about GVExport, finding help, and how to contribute. 