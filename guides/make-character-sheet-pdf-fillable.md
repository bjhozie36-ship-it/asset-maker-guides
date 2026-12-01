# Make a character sheet PDF fillable, and keep it that way

Your character sheet is a flat PDF. Players want to type into it. And the art will change again before the next release. Here is how to add the fields once and not lose them.

## Why the fields keep getting lost

Form fields are separate boxes that sit on top of the page at fixed positions. They are not part of your artwork.

- **You export a new PDF from your layout program:** the new file has the new art and none of the fields you added to the old file.
- **You change the layout:** fields that were placed by hand now sit over the wrong boxes.

So the real job is not making one sheet fillable. It is keeping the field layout somewhere you can apply it again.

## Fix 1, free: build the form in LibreOffice

LibreOffice Writer can hold form controls and export them as a fillable PDF.

1. Place your sheet art as an image on the page.
2. Choose View - Toolbars - Form Controls. The [Form Controls help page](https://help.libreoffice.org/latest/en-US/text/shared/02/01170000.html) lists the controls, including Text Box and Check Box. Design Mode "Toggles the Design mode on or off."
3. Draw a Text Box or Check Box over each spot on the sheet and give it a clear name.
4. Export as PDF and tick Create PDF form. The [PDF export help](https://help.libreoffice.org/latest/en-US/text/shared/01/ref_pdf_export_general.html) says the result "can be filled out and printed by the user of the PDF document."
5. Keep the LibreOffice file. When the art changes, swap the image, check the boxes still line up, and export again.

This costs nothing and keeps your fields in a file you control. The work is placing every field by hand the first time, and re-checking alignment after each art change.

## Fix 2, paid: save the field layout and apply it to the next PDF

I make [Sheet Fields](https://bhoz4.itch.io/sheet-fields?utm_source=github&utm_medium=guide&utm_campaign=make-character-sheet-pdf-fillable) ($15). You place named text fields and checkboxes on a plain PDF. It saves the field layout as JSON. When a later PDF has matching page geometry, you apply the same layout to it and export a fillable PDF. You keep working from the PDF your layout program exports. You unzip it and open index.html in desktop Chrome. The download includes a worked sample and a quick-start guide.

> It places text fields and checkboxes only. It needs desktop Chrome 140 or newer and an unrotated, unencrypted plain PDF. A saved layout only fits a later PDF with matching page geometry, so a resized or re-paginated sheet needs fields moved. Review alignment after each revision.

[Try the free demo in your browser](https://bhoz4-tools.pages.dev/try/sheet-fields/). It runs on the built-in sample or your own files, and nothing is uploaded. It allows 8 fields on a sheet. Export is in the full version.

## Which one to use

- One sheet that rarely changes: Fix 1.
- You need other control types, such as list boxes or option buttons: Fix 1.
- A sheet you revise often in another layout program, with the same page size each time: Fix 2 saves placing the fields again.

---

Written by the maker of Sheet Fields. The tool was built with an AI coding assistant. This site is not affiliated with LibreOffice.
