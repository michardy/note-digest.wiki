## About
This page is a list of issues that have been encountered while using notedigest as well as potential solutions.

## Problems
1. The scanning process is to arduous.  I have a tendency to winding up being behind on scanning notes and importing them into the system. Once I start running more than a week behind I give up on scanning them because it would take too long. Also the only scanner known to work with this system is entirely manual.  (There may be other scanners that work)
2. Input requirements may be too strict.  Sections that lack a valid chapter header above them are dropped.  Lack of headings on notes taken in class is one of the reasons that I am frequently behind on scanning notes.
3. It is impossible to maintain more than one notebook at a time.
4. There is no way to append to a chapter without deleting the entire notebook and reprocessing the entire notebook. (The situation would be worse if you wanted to insert into the middle of the notebook because you would have to re arrange the input images. Range selectors might make this easier)
5. There is no way to correct Notedigest output short of updating Notedigest or photoshoping the input images and reprocessing the entire notebook.  It might also be nice to be able to promote or demote headers.
6. Old notebooks and old notebook pages are not updated with newer features.
7. Definitions cannot span two or more pages.

## Solutions
1. Scanning is too hard
    * Build a color calibration system
    * Get scanning to work on a phone
        - How does this work? Is there a server? Where?
2. Input requirements are too strict. This one may be hard to fix.  The strict heading requirement helps ensure I can find things in my notes.  
    * Allow editing in new sections
3. It is impossible to have more than notebook.
    * Notebook folder system
4. Appending to chapters.
    * Store the notebook as objects and render it to HTML or other output with a display program.  This allows new objects to be implicitly added to the last chapter if no new chapter is created.  A dialog to ask which chapter to append to might also be useful.
5. Editing output.
    * Store the notebook as objects.  This allows blobs to dragged into the correct section and the division of conjoined blobs.
6. Lack of updates to old pages and notebooks
    * Store the notebook as objects and render it to HTML or other output with a display program.