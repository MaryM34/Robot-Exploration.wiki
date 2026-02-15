The goal of the mapping algorithm is to create an accurate representation of the environment to which the agent has been deployed, faithfully reflecting the real structure of the surroundings in order to enable safe navigation within that space. For the algorithm to operate correctly, the mapping robot must be capable of mapping, navigating, and exploring the environment using a laser scanner while simultaneously localizing itself on the map being generated (SLAM). After initialization, the robot collects the first measurements of the surrounding area and constructs an initial map based on laser sensor data. The position in which the robot starts is treated as the initial coordinate  of the reference frame. During the first mapping phase, the robot obtains a partial representation of the environment, including fragments of walls and objects present in the room. The resulting map is then analyzed to identify potential exploration points by algorithms described below.

BUG

The proposed variant of the BUG algorithm does not rely directly on the mobile robot moving along obstacles or walls. Instead, it identifies occupied cells on the map and classifies them as potential exploration points. This results in generating a line of potential exploration points along the walls and obstacles on the map. I chose this approach after analyzing how the occupancy grid map is constructed by the robot. During mapping, fragments of walls are continuously recorded. The target points are determined at the boundaries where occupied cells meet unknown areas. The points will be generated until the mapped environment is fully enclosed and all obstacles in the area have been circumnavigated.

RRT

The Rapidly‑Exploring Random Tree (RRT) is an algorithm designed for efficient exploration of a search space by randomly generating sample points. These points are used to extend the edges that form the branches of the random tree. The RRT tree consists of nodes and edges, and it is built incrementally from samples drawn from the search space. By design, it naturally tends to grow toward large, unexplored regions. The expansion of a branch stops when it encounters an obstacle. Due to the continuous expansion of the tree, the use of RRT provides a guarantee of full coverage of the mapped environment, which makes it effective for exploration.

This repository is a modified version of the original project https://github.com/hasauino/rrt_exploration


