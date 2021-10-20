# Get video frame

There are two ways to grab frames from video: `opencv` (`VideoCapture`), and offline. Both are equally _slow_. It seems to be limited by the video file being constructed for the purpose of frame to frame by codec. There are solutions suggested by others using multithreading. However, since we are to preprocess videos in backend w/ a DB support, multithreading will be replaced by a queue system for scaling. Thus, here we will discuss `opencv` and `ffmpeg`.

## ffmpeg

`ffmpeg -i <video file> img%04d.png`. This will create `image<frame index as Int>.png` in _this_ folder.

## VideoCapture

[source](https://www.geeksforgeeks.org/python-program-extract-frames-using-opencv/):

```python
# Program To Read video
# and Extract Frames
import cv2
  
# Function to extract frames
def FrameCapture(path):
      
    # Path to video file
    vidObj = cv2.VideoCapture(path)
  
    # Used as counter variable
    count = 0
  
    # checks whether frames were extracted
    success = 1
  
    while success:
  
        # vidObj object calls read
        # function extract frames
        success, image = vidObj.read()
  
        # Saves the frames with frame-count
        cv2.imwrite("frame%d.jpg" % count, image)
  
        count += 1
```
Instead of `imwrite` to create image on disk, one could also hold them in memory for further processing. This decision depends on the workflow you are designing. In our case, image will be dumped to disk first, then meta data (eg. image size, grayscale) be extracted and managed by backend. This step will be completely separated from ML steps.

# Load image & data

First, regardless the loading methods, you get [tf.data.Dataset](https://www.tensorflow.org/api_docs/python/tf/data/Dataset) in return.

- [load from disk](https://www.tensorflow.org/api_docs/python/tf/keras/utils/image_dataset_from_directory): 

```python
tf.keras.utils.image_dataset_from_directory(
    directory,
    labels="inferred",
    label_mode="int",
    class_names=None,
    color_mode="rgb",
    batch_size=32,
    image_size=(256, 256),
    shuffle=True,
    seed=None,
    validation_split=None,
    subset=None,
    interpolation="bilinear",
    follow_links=False,
    crop_to_aspect_ratio=False,
    **kwargs
)
```