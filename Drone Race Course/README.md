# Drone Race Course

The Drone Race Course pits teams against each other to see who can go through the course the fastest. 

---

## Overview

Your Tello EDU drone must autonomously navigate a U-shaped course, moving from gate-to-gate in numerical order. Each gate is identified with one Apriltag (from the [tag16h5 family](https://chaitanyantr.github.io/apriltag.html)) starting from 0. Each gate is broken up into four different lanes, those being the top left, top right, bottom left, and bottom right, and a center merge lane. 

Each team is assigned a lane which their Tello must fly to, unless there is another Tello in the way, in which you must move to the center merge lane and then move back on the next gate (unless its specified lane continues to be blocked). Each team must go through all gates within the course using either their assigned lane or the center merge in the case of blockages, with the fastest teams getting the most points.

There are three phases, qualifiers, semi-finals, and finals. Each team competes during the qualifiers against as many unique teams until three rounds have been completed. The lowest scoring teams are then cut until there are six teams remaining, in which the semi-finals start. There are two rounds in the semi-finals before all teams but the top three are cut, which leads into the finals. The top three teams compete for two more rounds, ultimately deciding first, second, and third. 

In the case of a tie for any position, a one-versus-one round will occur. Points gained from a tiebreak are not considered for overall challenge scores, they only work to break the tie.

---

## Challenge Info

The sections below detail information related to specific aspects of the challenge. Please refer to these so that your team better understands what is expected.

## Gate Structure

Every gate used in the challenge is a [30 inch fiberglass gate](https://premierrc.com/collections/race-gates/products/10687). They have a 30 inch by 30 inch fly-through window, which is a little tight when broken up into five separate lanes. Please ensure your code follows the provided spacing so that we minimize crashes.

Given you are working from the center of the gate (not the Apriltag), we define each lane to be approximately 267 millimeters away diagonally (Example: Top left is 189 millimeters up and 189 millimeters left).

## Apriltags

As mentioned previously, each Apriltag belongs to the [tag16h5 family](https://chaitanyantr.github.io/apriltag.html), which are simply the smallest and easiest to see from far away. There are 30 unique combinations within the family, ranging from 0-29. 

You do not need to use the Apriltags for navigation, but they are a common and useful tool in computer vision, most commonly deployed in autonomous robotics settings. So long as your teams finds some way to tell the drone where its lane is, then you're good for that part.

## Course Flight Logic

Below is what your drone should do during the challenge:

1. Takeoff
2. Look for next Apriltag (or otherwise identify the next gate)
3. Calculate how to move to the center of your lane
4. Check if your lane is empty
5. Move to specified position

   5a. Move to assigned lane given it is empty

   5b. Move to center lane given assigned lane is full

6. Repeat steps 2-5 until the course is done

The course starts at gate **0** and ends at gate **3**, so once you get to your position in the gate, you can have your drone move forward and land to finish the challenge.

---

## Provided Files

We will be providing files for this challenge soon, as we have finished development.

Optional skeleton code

---

## Recommended Steps

1. Design and implement a method of finding the center of the gate, using the Apriltags or another method of your choice, through the Tello EDU's camera.
2. Find a way to specify the four different lanes given the center of the gate.
3. Develop a way to have the Tello EDU drone navigate to each of the positions (TL, TR, BL, BR, and center)
4. Find a way to have the Tello EDU move to the center only when there is a Tello in the lane it is assigned to

---

## Grading

Grading criteria will be provided once we finalize the scores of our challenges

---

## Educational Value

This challenge teaches students about Python coding, computer vision, applied AI for UAS, as well as reinforces soft skills related to teamworking and problem-solving.

---

## Video

Here are two videos, one from [my phone](https://youtube.com/shorts/7LUJOxcZdDU?si=cHSwxHLbaixOXU-s) showing the drone moving around and one from [my laptop](https://youtu.be/rn0b1DZPEDU?si=3Co12K7x_uQJyySU) showing the related terminal outputs. The Tello EDU drone has to navigate through two gates, both with Tello drones in different lanes. The Tello that is flying is set to use the top left lane, so the first gate (#0) is blocked while the second gate (#1) is unblocked. This is why we see the Tello drone go to the center for the first gate (#0) while it goes to the top left for the second gate (#1).

---

## Questions?

Feel free to reach out via the event's Discord through a ticket, or send an email to the organizers
