# Encrypted Drone Course

The Encrypted Drone Course increases the complexity compared to the Drone Race Course through the inclusion of encrypted QR codes that the drone must decrypt and act upon for each gate.

---

## Overview

Your Tello EDU drone must autonomously navigate a U-shaped course, moving from gate-to-gate in numerical order. Each gate is identified with one Apriltag (from the [tag16h5 family](https://chaitanyantr.github.io/apriltag.html)) starting from 0 and has related encrypted QR codes. Your drone must navigate to the center of each gate, using the related Apriltag or not, decrypt the QR codes, and store only the correct QR code information (there is only one legitimate QR code per gate). Once inside the center of the gate, your drone must then operate on the correct QR code's movement information. After that, go to the next gate and repeat the process until the course is finished!

---

## Challenge Info

The sections below detail information related to specific aspects of the challenge. Please refer to these so that your team better understands what is expected.

## Gate Structure

Every gate used in the challenge is a [30 inch fiberglass gate](https://premierrc.com/collections/race-gates/products/10687). They have a 30 inch by 30 inch fly-through window, so there is plenty of space to fit a Tello into the center. Regardless of how your team plans on moving to the center of the gate, you should have plenty of room to account for minor flight deviations (something the previous gates struggled with).

## Apriltags

As mentioned previously, each Apriltag belongs to the [tag16h5 family](https://chaitanyantr.github.io/apriltag.html), which are simply the smallest and easiest to see from far away. There are 30 unique combinations within the family, ranging from 0-29. 

You do not need to use the Apriltags for navigation, but they are a common and useful tool in computer vision, most commonly deployed in autonomous robotics settings. So long as your teams finds some way to tell the drone where the center of the gate is, then you're good for that part.

## Encrypted QR Codes

Every QR code is encrypted using the same key and algorithm, so your team needs to perform some cryptanalysis to generate a keystream that will let you decrypt other QR codes during the course itself. We will provide an example encrypted QR code (using a different key than last years) and its associated plaintext, which will always contain more commands than a QR code in the course.

Below is how the QR code's plaintext is formatted. Each QR code consists of a Python dictionary, where the key is the gate number (which you will need to ensure is the same as the gate you are navigating towards) and the value is an ordered list of movement commands (commands are in order left to right) delineated by commas. 

Some commands contain numbers, which are delineated by a space character, which specify what the command should do, while other commands do not. Your code should be able to handle both commands with and without numbers. Every command within the list will be a valid DJI Tello command, so please refer to [DJI's official documentation](https://djitellopy.readthedocs.io/en/latest/tello/#djitellopy.tello.Tello.move_back).

```python
{gate_number: ["movement_command number", "movement_command"]}
```

## Course Flight Logic

Below is what your drone should do during the challenge. NOTE, your drone should be scanning for QR codes while moving to the center of the gate:

1. Takeoff
2. Look for next Apriltag (or otherwise identify the next gate)
3. Calculate and move to the center of the gate

   3a. Scan for the QR code(s) associated with the gate
   
   3b. Decrypt the QR code(s) and identify the legitimate one
   
   3c. Store legitimate QR code movement commands
   
5. Execute legitimate QR code movement commands
6. Repeat steps 2-4 until the course is done

The course starts at gate **0**. The **last gate** and **incorrect gates** will always contain a **land command** to end the run.

---

## Provided Files

Below are the files we are providing to teams for this challenge. We may provide more information or change the information we provide, but we will not take away information once we provide it so that no teams have an unfair advantage. We will notify all teams when changes are made through the Discord, so look out for that!

Apriltag PDF
Optional skeleton code
Sample encrypted QR code
Sample encrypted QR code plaintext
Test encrypted QR codes: Test 1, Test 2, Test 3

---

## Recommended Steps

1. Find a way to generate a keystream given the sample encrypted QR code and its plaintext
2. Use keystream to decrypt the three test QR codes and inspect their outputs
3. Design and implement a method of finding the center of the gate, using the Apriltags or another method of your choice, through the Tello EDU's camera.
4. Design and implement a method of finding, decrypting, and selecting the legitimate QR code given a gate number using the Tello EDU's camera
5. Merge gate and QR code functionalities into a unified script

   5a. Recommended to test without flying first and then add flying

---

## Grading

Grading criteria will be provided once we finalize the scores of our challenges

---

## Educational Value

This challenge teaches students about cryptanalysis, Python coding, computer vision, applied AI for UAS, as well as reinforces soft skills related to teamworking and problem-solving.

---

## Video

Here is our [video](https://www.youtube.com/watch?v=GVJd_MzyqwA) illustrating the drone doing an outdated course, operating on only the correct encrypted QR codes associated with the Apriltag for the gate.

We plan on making an updated video, which will replace this video in the future.

---

## Questions?

Feel free to reach out via the event's Discord through a ticket, or send an email to the organizers
