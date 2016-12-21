# How this customization works

First of all, please note that this customization is based on the 
[Font configuration in PDF2](http://www.elovirta.com/2016/02/18/font-configuration-in-pdf2.html) topic written by 
Jarno Elovirta.

I've chosen the second approach, when the font mapping mechanism is disabled (the ``org.dita.pdf2.i18n.enabled`` parameter is **false**).

The entire customization is implemented in the [commons-attr.xsl](https://github.com/radu-pisoi/com.oxygenxml.pdf2.font.config/blob/master/Customization/fo/attrs/commons-attr.xsl) stylesheet, where
I have modified some attribute sets defined by the DITA-OT PDF plugin:

* in the **__fo__root** attribute set is specified the **Roboto** font. 
This will impose the **Roboto** font for the entire PDF document.

* in the **common.table.body.entry** attribute set is verified the language(@xml:lang) of the current table entry. 
Depending on that is selected a certain font, [Google Arimo](https://fonts.google.com/specimen/Arimo) for Hebrew or 
[Google Amiri](https://fonts.google.com/specimen/Amiri) for Arabic.   



