When using [Zotero](https://zotero.org) for reference management, you may on occasion want to work with the PDF files from outside of Zotero.  For example, if you're a [DEVONthink](https://www.devontechnologies.com/apps/devonthink) user, you will at some point discover the power of indexing your local Zotero database from DEVONthink.  However, when viewing or manipulating the PDF files from outside of Zotero, you may run into the following problem: when looking at a given PDF file, _how do you find out which Zotero entry it belongs to_?

I developed [Zowie](https://github.com/mhucka/zowie) (a loose acronym for _"**Z**otero link **w**r**i**t**e**r"_, and pronounced like [the interjection](https://www.merriam-webster.com/dictionary/zowie)), an open-source program to help deal with this problem.  Zowie scans through the files in a local Zotero database, looks up the Zotero bibliographic record corresponding to each PDF file found, and writes a [Zotero select link](https://forums.zotero.org/discussion/78053/given-the-pdf-file-of-an-article-how-can-you-find-out-its-uri#latest) into the PDF file and/or certain macOS Finder/Spotlight metadata fields (depending on the user's choice).  A Zotero select link has the form `zotero://select/...` and when opened on macOS, causes the Zotero desktop application to open that item in your database.  Zowie thus makes it possible to go from a PDF file opened in an application other than Zotero (e.g., DEVONthink, Adobe Acrobat), to the Zotero record corresponding to that PDF file.

In DEVONthink, I index the folder containing my local Zotero database of PDF files. Using Zowie to write the Zotero select link into the Finder comments of every PDF file means that within DEVONthink, the Zotero link will appear in the _Annotations & Reminders_ inspector, in the Finder Comments box. For example:

![image|660x500, 50%](upload://qb7mTPQYwAFZzlefbJmCJ6AvLoS.png) 

The nice thing about having the Zotero select link accessible from DEVONthink is that you can create smart rules to manipulate it further. For example, I use the following smart rule to copy the Zotero select link from the Finder Comments to the "URL" field of each PDF file indexed in DEVONthink:

![image|690x341, 75%](upload://1Bu5NQqyai39aTPeMZlcuVGzI5M.png) 

where the following is the simple embedded script:

![image|690x240, 75%](upload://i4N9exnCaVmDeSogWNJKuedSf5Q.png) 

[Zowie](https://github.com/mhucka/zowie) is written in Python 3, and at the moment, Zowie needs the user to have a Python environment on their computer in order to run. Zowie is available [from PyPI](https://pypi.org/project/zowie) for installation via `pip`; it can also be obtained from the [project home on GitHub](https://github.com/mhucka/zowie).

As with all such open-source user-contributed software, there are no guarantees about safety, functionality, or support. I hope it works for you, but I can't promise that something terrible won't happen to any of your files, or your computer.