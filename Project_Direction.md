# Project Direction

Questions/Comments/Proposals that apply to the overall project can be added 
here for comment by other contributors to this project.

-   Q.  Should we consider using black to format our code?
    - PROs: 
        -   This may eliminate discussion or "squabbles" about how code 
            should be formatted. 
        -   Black tends to minimize diffs between code changes.
    
    - CONs:
        -   Black may choose to continue lines out to 89 before breaking.
            -   Travis found  this out by talking to the Black developoer at
                PyCon 2019.

-    A.  In a discussion at our meeting May 14, it was decided not to use 
         black to format the source code for this project.  Black will be removed from the requirements.txt file in a subsequent update.


[Return to Home](home)