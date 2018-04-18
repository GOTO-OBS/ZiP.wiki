## Things that still need doing

* Make executable
* At the moment the program assumes a comprehensive PSF fit (high order polynomial). It will crash if lower. I will fix this, but with the current GOTO PSF a simple model will ruin the subtraction. 
* A better F-ratio method
* A comprehensive fits checker (to make sure input files are compatible with the program)
* A way to do multiple subtractions at the same time. This won't slowdown the process (we have a lot of spare cores!), so still looking at about 45s (at least for 4 scopes)
* Put in some test images (GOTO files are too large!)
* Quantitative [[tests]]
* Add a transient extractor? 


## Current progress

To run ZiP at the moment.

`Python3 ZOGYP.py [image1] [image2]` 

or to test 

`Python3 ZOGYP.py test` 