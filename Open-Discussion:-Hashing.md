We currently use md5 to hash the images. We want to switch to something more lightweight or to something more useful than md5

Different Options:
- oshash: 
Turns out oshash has a minimum file size requirement of 128 KB
Most of my images are less than 48 KB in size
- imohash:
Turns out imohash is about 2x faster to hash than oshash is
But it scans the whole file. We only want the content picture
- imagehash:
Perceptual hashing. The application has a similarty search where it uses faiss (https://github.com/facebookresearch/faiss). It works based on vectors. Maybe we can than depreciate faiss in the long term with imagehashes, but I haven't found a explanation of the benefits and drawbacks.