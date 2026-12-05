---
title: Weeblebot
layout: single
permalink: /projects/weeblebot
toc: false
author_profile: true
header:
    teaser: /assets/images/weeblebot.jpg
excerpt: "I worked with a couple fellow undergrads in the BADGER Lab on the ongoing Weeblebot project, a two-wheeled robot that balances passively from its unique drivetrain geometry."
last_modified_at: 2026-12-5
classes: wide
---
I worked with a couple fellow undergrads in the BADGER Lab on the ongoing Weeblebot project, a two-wheeled robot that balances passively from its unique drivetrain geometry. The extreme negative camber of the wheels results in a very large effective radius of curvature at the point of contact with the ground, allowing it to passively balance like a weeble.

My first goal with Weeblebot was to resolve a versioning conflict between our Raspberry Pi (running Debian Buster to support ROS Noetic) and an incompatible Pi Camera v2, which would only work on a more recent Debian version. An attempt to upgrade the Debian version had broken the ROS installation, so I learned how to implement a Docker container for ROS to run inside. I tinkered with a couple candidate images before settling on one and writing some shell scripts to automatically rebuild our catkin workspace on startup.

![image-right](/assets/images/weeblebot.jpg){: width="30%" .align-right}
After getting the robot moving, I found that our existing method of manually inputting motor speeds made it hard to achieve any level of precise driving. To make the robot more interactive and help us test the atypical system dynamics, I wrote several ROS nodes to take live motor speed inputs from an off-the-shelf gamepad. This change made it possible to exhibit the robot at Engineering Expo, a community STEM event where lab groups and student clubs share their work with visiting school groups. Driving at this event helped us uncover a big stability issue when spinning too fast, which we worked to incorporate into our controls moving forward.

The last development I worked on was adding state estimation via Extended Kalman Filter (EKF) to fuse wheel odometry and IMU readings. The highly variable contact geometry means that just knowing the wheel rotation histories isn't enough to determine position with dead reckoning alone, so the hope was that measuring orientation and acceleration would make it easier to close the loop and maintain a straight driving path. I found the `robot_localization` ROS package but had challenges implementing it without having some understanding of the background theory, so I spent a semester mostly focused on theoretical understanding before integrating it with the rest of our ROS nodes.