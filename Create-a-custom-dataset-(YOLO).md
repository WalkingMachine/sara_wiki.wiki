[https://timebutt.github.io/static/how-to-train-yolov2-to-detect-custom-objects/](https://timebutt.github.io/static/how-to-train-yolov2-to-detect-custom-objects/)

### Requirements
* ffmpeg
* Darknet
* CUDNN
* CUDA
* BBoxLabelTool

### Steps
1. Record a video of the object
2. Upload the video to google drive
3. ffmpeg -i filename -vf fps=4 name%d.JPEG
4. Create folder with number according to class (ex : 002) in folder Images, Examples and Labels.
5. Start BBoxLabelTool, write your class number on top, ex: 002, load, and start labelling
6. Convert the label file to YOLO format using the [convert.py](https://github.com/Guanghan/darknet/blob/master/scripts/convert.py) file, the file need to be in the class folder. A [**fix**](https://github.com/Guanghan/darknet/pull/4/files) need to be applied to the convert file.
7. Be sure the first number of your bounding box is the class number. If not, use "sed -i '/^[0-9]/ s/./#/' *.txt" and replace the # by the class number.



**Note** : ImageNet labels to YOLO : https://github.com/Guanghan/darknet/pull/1/commits/32b81c2ac0eefd3ece27f5f31fe06fae51ce2ef0
