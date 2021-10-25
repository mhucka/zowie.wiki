When using [Zotero](https://zotero.org) for reference management, you may on occasion want to work with the PDF files from outside of Zotero.  For example, if you're a [DEVONthink](https://www.devontechnologies.com/apps/devonthink) user, you will at some point discover the power of indexing your local Zotero database from DEVONthink.  However, when viewing or manipulating the PDF files from outside of Zotero, you may run into the following problem: when looking at a given PDF file, _how do you find out which Zotero entry it belongs to_?

Using Zowie to write the Zotero select link into the Finder comments of every PDF file means that within DEVONthink, the Zotero link will appear in the _Annotations & Reminders_ inspector, in the Finder Comments box. For example:

<div align="center">
<figure>
<img width="400px" src="https://github.com/mhucka/zowie/blob/main/.graphics/devonthink-finder-comments.png">
</figure>
</div>

The nice thing about having the Zotero select link accessible from DEVONthink is that you can create smart rules to manipulate it further. For example, I use the following smart rule to copy the Zotero select link from the Finder Comments to the "URL" field of each PDF file from my Zotero storage folder indexed in DEVONthink:

<div align="center">
<figure>
<img width="550px" src="https://github.com/mhucka/zowie/blob/main/.graphics/devonthink-smart-rule.png">
</figure>
</div>

where the following is the simple embedded script:

<div align="center">
<figure>
<img width="550px" src="https://github.com/mhucka/zowie/blob/main/.graphics/devonthink-smart-rule-script.png">
</figure>
</div>

## Dealing with network delays

Since Zowie works by querying the Zotero servers over the network, and since uploading a newly-added file in Zotero takes time, there can be significant delays between the time you add a new entry to Zotero and the time Zowie can get an answer from Zotero. However, if you index your Zotero database folder in DEVONthink, it will notice new PDFs almost immediately.  If you use the rule above, it will often fail because Zowie will get invoked too soon after you add new files to Zotero.

A workaround for this problem is to add a delay to the execution of the DEVONthink smart rule. Since DEVONthink does not offer a "pause" or "delay" smart rule action, you have to write a little bit of AppleScript to do it.  Here's what I do.  I have 2 actions in the smart rule:

<div align="center">
<figure>
<img width="550px" src="https://github.com/mhucka/zowie/blob/main/.graphics/devonthink-smart-rule-2.png">
</figure>
</div>

You see there are 2 actions in the rule. The first action is this delay script:

<div align="center">
<figure>
<img width="550px" src="https://github.com/mhucka/zowie/blob/main/.graphics/devonthink-delay-script.png">
</figure>
</div>

and then the second action is the script to invoke Zowie show above.