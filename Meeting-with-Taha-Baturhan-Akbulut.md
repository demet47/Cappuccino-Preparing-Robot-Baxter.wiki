[Taha Baturhan Akbulut](https://github.com/tbaturhanakbulut) is a research student in COLORs lab. He had worked on the robot we selected to operate on, Baxter. Thus we decided to make a small interview with him to gain some cues on how to proceed. Below is what we have collected:

- __What has he done with Baxter?__
    - Worked on an existing repo that gives Baxter dynamic facial expressions. Related links below:
        - [Link 1](https://github.com/bilgehannal/baxter_face_software)
        - [Link 2](https://github.com/bilgehannal/baxter_face_software_gui_controller)
    - Worked on teaching Baxter how to tie up a rope, using the same CNMP repository we are to utilize for our project. The resulting work can be followed from below:
        - [Link](https://arxiv.org/abs/2209.13850)
        - [PDF](https://www.cmpe.boun.edu.tr/~emre/papers/Baturhan-2023-ICRA.pdf)
        - [Video](https://www.cmpe.boun.edu.tr/~emre/videos/Baturhan-2023.mp4)

- __What were the main challenges he faced while working with Baxter?__
    - Since the device is old, he had to work with some old versions of Phyton (2) and ROS (kinetics). Also there were some frequent errors occuring related to the machine, not the code. 
    - He couldn't run the external ROS packages, he had to run them with Python3. He had some difficulties with Baxter packages too.

- __Do we need to learn ROS from scratch much or is it enough if we learn it when we need it and as much as we need?__
    - It would be enough if we learned when needed.


## Extra Informations:
- For the paper he published, he followed a solution where he divided the task of tying a rope into pieces. He says this increased accuracy since the behaviour of the rope after some discrete actions were a little unpredictable.
- When we are giving data to CNMP, one of the datas will be image data.
- Running something on Baxter and training a machine to give Baxter movement directives is two seperate work that are discrete.
- We can move the head(?) and eyes of Baxter to directions.
- To better understand CNMP, we can take a look at Gaussian Process. CNMP basically transforms this knowledge to neural network utilization. 