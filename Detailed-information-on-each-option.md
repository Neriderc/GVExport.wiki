This page lists detailed information on the options available in GVExport.

NOTE: This wiki may (or may not) reflect recent changes. Some functionality described might not yet be released, and some new functionality might not yet be described here.

## People to be included

This section lets you choose what information you would like displayed in the output. Note that if you have anything in the webtrees clippings cart, you will be given the option to use these instead of the options in this section.

### Include anyone related to

This is our starting point. Choose a person to base the diagram around. You might choose yourself.

Once you've chosen someone, click the arrow at the end of the below box in order to add the PID to the list. You can then choose more people to add as starting points (optional).

Anyone in the person selection box and anyone in the PID list will be included when the diagram is created, however, only information in the PID list will be remembered the next time you load the page (and only after running the update or download).

When you next come to the page, the default individual or the last individual you were looking at in webtrees will be loaded to the selection box as a default action of webtrees, so be sure to double check you are only including individuals you are looking for.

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

#### Spouses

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

#### Stop processing on

If the module reaches this person, don't grow the tree from here. For example, if you chose yourself as the starting point, you might want to include all of your blood relatives except your mother's side of the family. Add your mother as a person to "Stop processing on". The tree will still include your mother, but it won't include her parents, siblings, etc.

#### Mark not blood-related people with different color

Where spouses are included and are not blood-related to anyone in the "Include anyone related to" field, if this option is selected they will be highlighted in a much duller colour than the standard blue/pink for relatives.

Note that when this option is selected, and non-relatives are found in the selected records, then a full tree scan is performed to identify if an individual is related by a more distant link (see next option).

#### Ignore unseen links to speed up relative check

This option is only available when the previous option is selected. When the option to display non-relatives in a different colour is selected, normally a scan is performed starting from the starting individuals and branching to all relatives regardless of display settings. This ensures that if a person is related via a link not displayed, they will still show as related.

Disabling this option can greatly speed up the generation of the diagram on larger trees, but may reduce accuracy of the colouring of non-relatives.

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

### Add photos

Whether to display the photo from the individual's page in the tree. This is only supported for Decorated and Combined diagram types.

### Add URL to individuals and families

For SVG (and by extension PDF) output, links can be included. This way you can click on the person in the diagram to be taken to their webtrees page.

### Abbreviated place names

There are several options to shorten place names (for place of birth, place of marriage, place of death) .

#### Full place name

The place name is printed in full.

#### City and Country

The first and last section of the place name is used, using commas to split the sections. For example:
`London, England, United Kingdom`

Would be shortened to:
`London, United Kingdom`

#### City and 2 Letter ISO Country Code

The first and last section of the place name is used, using commas to split the sections. The country is then converted to the ISO3166-1-Alpha-2 country code. The CLDR display name is used for matching. The data comes from https://www.datahub.io/core/country-codes but has been modified as for example the original CLDR name for the United Kingdom is "UK", and the original CLDR name for the United States is "US". Matching against these countries for the purposes of abbreviation is therefore pointless. So changes have been made to make this work better. Please [open an issue](https://github.com/Neriderc/GVExport/issues/new/choose) if you find a country is not abbreviating correctly.

For example:
`Calgary, Alberta, Canada`

Would be shortened to:
`Calgary, CA`

#### City and 3 Letter ISO Country Code

The first and last section of the place name is used, using commas to split the sections. The country is then converted to the ISO3166-1-Alpha-3 country code. The CLDR display name is used for matching. The data comes from https://www.datahub.io/core/country-codes but has been modified as for example the original CLDR name for the United Kingdom is "UK", and the original CLDR name for the United States is "US". Matching against these countries for the purposes of abbreviation is therefore pointless. So changes have been made to make this work better. Please [open an issue](https://github.com/Neriderc/GVExport/issues/new/choose) if you find a country is not abbreviating correctly.

As an example:
`Calgary, Alberta, Canada`

Would be shortened to:
`Calgary, CAN`

### Advanced settings

This section has some additional settings, and can be accessed by selecting the option to "Toggle advanced settings".

#### Show Individual ID

Whether to include the webtrees Person ID in the output.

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

#### Show Family ID

Whether to include the webtrees Family ID in the output.

#### Show Marriage Date

Whether to show the date of marriage in the output.

##### Year

Just show the year of marriage.

##### Full date

Show the full date of marriage.
 
#### Show Marriage Place

Whether to show the place of marriage in the output.

#### Number of iterations

This relates to GraphViz's attemps to minimise the number of crossings on the graph. See [the GraphViz documentation](https://graphviz.org/docs/attrs/mclimit/) for more information.

#### DPI

For output such as JPG and PNG, this setting will product higher quality output when it is larger, but will also increase the file size. Smaller values will produce smaller files, but the quality will be worse and if the value is too low you may not be able to read text.

#### Space

These options affect the distance between nodes on the diagram.

##### Between generations

How close you want generations on the output. For example, for left to right output, smaller numbers will bring the columns of individuals closer together, while larger numbers would push them further apart.

#### Between individuals on the same level

How close you want the individuals of the same generation on the output. For example, for left to right output, smaller numbers will mean less space vertically between the boxes, while larger numbers would push them further apart.

## Output settings

This lets you choose the output file. Previously there were more options, but with the addition of the browser preview it made sense to move them to the appearance section.

### Output file type

The output type you want. This is ignored when rendering in the browser, it is only used when rendering on the server. Types other than DOT require GraphViz to be [installed on the server](https://github.com/Neriderc/GVExport/wiki/Installation-of-GraphViz).

## Submission buttons

### Update

This button displays or updates the diagram in the browser. Note that you can click the X to close the side panel if it is in the way.

With the diagram in the browser, you can click and drag to move around, and scroll to zoom in and out.

### Download

This button will download a file in the format chosen in the "Output file type" setting. If you have [GraphViz installed on the server](https://github.com/Neriderc/GVExport/wiki/Installation-of-GraphViz), many options are available. If GraphViz is not installed, version 2.1.9 and later allow you to download SVG, PNG, and JPEG in addition to the GraphViz DOT format. 

If you don't have access to install GraphViz on your server, see [this post](https://www.webtrees.net/index.php/en/forum/4-customising/35801-display-complex-all-in-on-tree-with-gvexport?start=20#93222) that describes using the DOT file along with some Windows software to create output files.

### Reset

Clicking this with change all settings to their defaults and reload the page.