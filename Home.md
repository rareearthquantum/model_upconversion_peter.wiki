Welcome to the model_upconversion_peter wiki!

This is the code Peter Barnett wrote to model upconversion in the rare-earth crystal, as detailed in his [[MSc. thesis.| http://hdl.handle.net/10523/10507]]

It involves cython, which in turn involves compilation of some pyx code into c code, that is then compiled to machine code. It can be a trifle fiddly, but details are [[here. | Cython Compilation]]

The running is not particularly difficult, once the system is known, although there is an awful lot that goes on.


There are also two copies (at least) of the code; one that was sort of a working copy that's in this git repository, last modified by Peter in June 2019, and another in the subversion repository that was last committed in January 2021, with the message "Adding all the code I wrote," suggesting it is more complete. The svn version should be migrated to git, but it has to be done carefully. 