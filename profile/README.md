<p align="center">
  <a href="https://snakevla.github.io/"><img src="snakevla.webp" width="900" alt="The real snake robot crawls to a person under a board. The net and the route of the robot are drawn on the floor; the picture of its head camera is on the right."></a>
</p>

<h1 align="center">SnakeVLA</h1>
<p align="center"><b>A Vision-Language-Action Model for Snake Robots</b></p>
<p align="center">Okayama University, The University of Tokyo, Tsinghua University, Waseda University</p>
<p align="center"><a href="https://snakevla.github.io/"><b>Project page</b></a> | <a href="https://arxiv.org/abs/2612.50583"><b>Paper</b></a></p>

SnakeVLA turns a sentence and the picture from the robot's own head camera into the motion of all ten joints. To the best of our knowledge, it is the first vision-language-action model for snake robots. It is trained entirely in simulation and runs directly on the real robot.

| | |
|:--|:--|
| [**SnakeVL**](https://huggingface.co/SnakeVLA/SnakeVL) | Finds the target in the head camera. |
| **SnakeMap** | Expresses it relative to the virtual chassis ([Rollinson et al., 2012](https://doi.org/10.1080/01691864.2012.728695)), which stays steady while the head swings. |
| [**SnakeAct**](https://huggingface.co/SnakeVLA/SnakeAct) | Moves all ten joints toward the goal. |
| [**RubbleRoom**](https://huggingface.co/datasets/SnakeVLA/RubbleRoom) | 7,198 indoor scenes with one to three people in intact houses, among debris and under fallen slabs. |
