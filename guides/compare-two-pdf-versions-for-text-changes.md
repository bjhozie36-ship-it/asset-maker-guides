# Compare two PDF versions for text changes

You fixed some typos for a reprint or an ebook edition. Now you need to know that nothing else changed by accident. Here is how to check.

## Why it is hard

A PDF stores text placed on pages, not one running document. Two things get in the way of a clean comparison.

- **Pages shift:** one added line on page 12 can push text onto the next page, and then every later page looks different from the old edition.
- **Text has to be extracted first:** a PDF without a text layer, such as a scan, has no text to compare. Running headers, footers and hyphenated words can also show up as changes.

## Fix 1, free: compare the pages as pictures

[diff-pdf](https://vslavik.github.io/diff-pdf/) is "a tool for visually comparing two PDFs", released under the GPL.

1. Download it from its page.
2. Run `diff-pdf --view old.pdf new.pdf`. Its page says this "opens a window that lets you view the files' pages, identify their differences and zoom in on the details".
3. Or run `diff-pdf --output-diff=diff.pdf old.pdf new.pdf` to get a PDF that highlights the differences.

This works well when the pages line up. Once text reflows, every page after the change is marked as different.

## Fix 2, free: extract the text and compare it

pdftotext, from the poppler-utils package, "converts Portable Document Format (PDF) files to plain text" ([manual page](https://manpages.debian.org/bookworm/poppler-utils/pdftotext.1.en.html)).

1. Run `pdftotext old.pdf old.txt` and `pdftotext new.pdf new.txt`.
2. Add `-nopgbrk` if you do not want page breaks in the output. The manual says this option stops it inserting "page breaks (form feed characters) between pages".
3. Open both text files in a text comparison tool. On Windows, [WinMerge](https://winmerge.org/) is "an Open Source differencing and merging tool for Windows".

This ignores reflow, so it finds real wording changes. The cost is that you lose the page numbers, and line breaks and hyphens can show up as changes.

## Fix 3, paid: compare text and keep page numbers

I make [Edition Compare](https://bhoz4.itch.io/edition-compare?utm_source=github&utm_medium=guide&utm_campaign=compare-two-pdf-versions-for-text-changes) ($12). It compares the extracted text of a reference and a revised edition across pagination changes. You review replacements, additions and removals with their PDF page numbers. It also checks page counts and page sizes, and it exports a CSV report. You unzip it and open index.html in desktop Chrome. The download includes a worked sample and a quick-start guide.

> It needs PDFs with text layers, so scanned pages will not work. Headers, footers, hyphenation and changes in reading order can affect the text it extracts. It compares text, page counts and page sizes, not images or the look of the page.

[Try the free demo in your browser](https://bhoz4-tools.pages.dev/try/edition-compare/). It runs on the built-in sample or your own files, and nothing is uploaded. It compares the first 10 pages of each PDF. Export is in the full version.

## Which one to use

- Same layout, and you care about images and spacing too: Fix 1.
- Text reflowed and you are happy to search for each change by hand: Fix 2.
- Text reflowed and you want each change listed with its page number: Fix 3.

---

Written by the maker of Edition Compare. The tool was built with an AI coding assistant. This site is not affiliated with diff-pdf, Poppler or WinMerge.
