# Object Detection 

In the Object Detection challenge, teams must train an object detection model to classify differently colored shapes and perform relevant movements.

---

## Challenge Info

There are three colors, green, yellow, and purple, and three shapes, circles, triangles, and squares, making nine possible combinations. Teams are provided a dataset containing 4500 images and their respective YOLO V8 labels to train their model. Teams are allowed to use other object detection models if they wish, though new labels must be generated to fit the specified model

The object detection model must be able to detect and draw a bounding box around all nine colored shape combinations, but must only provide movement commands to the drone in the case of circles. The following are the respective movement commands for each circle:

Green Circle: move up 50, move down 100, move up 50

Yellow Circle: move forward 50, move back 100, move forward 50

Purple Circle: move right 50, move left 100, move right 50

The drone is only allowed to do each colored circle movement once, simply drawing the bounding box and not moving when seeing the same colored circle later on. Once all colored circle movements have been completed, the drone must move up 20 and then do a backflip (NOTE: the drone must have more than 50% battery to do the flip)

Judges will show different shapes one at a time to test the model's classification precision. Scoring will be done on both the model's ability to correctly detect and classify each colored shape, as well as the drone's ability to perform relevant movements related to each colored circle and after all three colored circles have been detected

---

## Provided Files

Provided are the raw images and their associated labels, which you can use to train a YOLOv8 model. Your team do not need to train a YOLOv8 model, but you'd have to generate your own labels for your model instead.

Raw image data (for training your own model)
YOLOv8 labels (pre-annotated bounding boxes and class labels)

---

## Recommended Steps

1. Pick the object detection model you want to use
2. Download the images (and labels if you want to make a YOLOv8 model)
3. Train or configure your model on the colored shape classes
4. Deploy your model on a Tello EDU drone to see if it can detect the colored shapes
5. Build the movement commands when certain colored circles are detected and once all three have been detected

---

## Grading

Grading criteria will be released once all challenges have been finalized

---

## Educational Value

This challenge teaches students about Python coding, multi-class computer vision, applied AI for UAS, as well as reinforces soft skills related to teamworking and problem-solving.

---

## Video

Here are two videos, one from [a phone](https://youtube.com/shorts/lY-6Xi5-xPc?si=l8Q2TFEgR_AsQG4a) and one of the [a laptop](https://youtu.be/ZePnqAD64Dg?si=zLVvHJAwPBdTLpGi), that shows the expected drone behavior. 

---

## Questions?

Feel free to reach out via the event's Discord through a ticket, or send an email to the organizers
