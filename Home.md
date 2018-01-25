# Bridge Degradation Segmentation

### Experiment ideas:

* don't black out non deck for a certain percentage of the training images (~10% maybe) so that the network can learn trees and stuff are not damage
* use a different optimizer than SGD, like adam or adagrad
* (x) black out non deck
* batch normalization (would be hard to implement since it changes the architechture)
* treat non-damage as ignored class (label -1)
* adjust learning rate
* (x) class weights
* (x) data augmentation
* post processing (for example remove tiny reebar exposure without delamination around it)
* different metrics


* (use full dataset)

