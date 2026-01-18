## 4WIS Robot Multi-modal Trajectory Planner

---

### Core Functions

* A multimodal global trajectory planning framework for 4WIS robots is proposed. By jointly designing a front-end multimodal path search and a back-end trajectory optimization module, the framework achieves an effective transition from multimodal paths to executable trajectories
* A multimodal path search method with explicit consideration of mode switching is introduced. Different motion modes are uniformly modeled during the global planning stage, improving the feasibility and consistency of the planned paths
* A segmented trajectory optimization method for multimodal motion is proposed. By integrating an improved safe corridor generation strategy with an optimal control formulation, multimodal paths are converted into continuous and executable trajectories

<p align="center"><img src="document/main.png" width="100%"></p>

> The front-end multimodal path planner has been published on arXiv: [https://arxiv.org/abs/2509.06115](https://arxiv.org/abs/2509.06115). ***The complete system code will be released after the acceptance of the system-level paper***

---

### Experimental Results

* Front-end Path Planning Experiments

<p align="center"><img src="document/exp1.jpg" width="80%"></p>

> The results demonstrate multimodal global paths generated through the cooperation of different motion modes in complex and constrained environments, validating the effectiveness of explicitly modeling mode switching in the path search stage

* Back-end Trajectory Optimization Experiments

<p align="center"><img src="document/exp2.jpg" width="80%"></p>

> The experimental results indicate that the proposed segmented trajectory optimization method can generate smooth, continuous, and dynamically feasible trajectories while preserving the original path structure

* Real-world Deployment Experiments

<p align="center"><img src="document/real.png" width="80%"></p>

> Real-world deployment on a physical robot platform further verifies the feasibility and robustness of the proposed planning framework, achieving closed-loop validation from global planning to real execution


<details>
<summary>点击查看中文版</summary>


## 4WIS 机器人多模态轨迹规划器

------------

### 基本功能

* 提出了一种用于 4WIS 机器人的多模态全局轨迹规划框架。通过前端多模态路径搜索和后端轨迹优化的协同设计，实现了从多模态路径到可执行轨迹的有效衔接
* 提出了一种显式考虑模态切换的多模态路径搜索方法。在全局规划阶段对不同的运动模式进行统一建模，提高了路径规划的可行性和一致性
* 提出了一种用于多模态运动的分段轨迹优化方法。通过将改进的安全走廊生成策略与最优控制问题相结合，将多模态路径转化为连续可执行的轨迹

<p align="center"><img src="document/main.png" width="100%"></p>

> 前端多模态路径规划器的论文已公开于 arXiv：[https://arxiv.org/abs/2509.06115](https://arxiv.org/abs/2509.06115)。***完整代码将在系统论文接收后统一开源***

--------------

### 实验效果

* 前端路径规划器实验

<p align="center"><img src="document/exp1.jpg" width="80%"></p>

> 展示了在复杂受限场景下，不同运动模式协同作用下生成的多模态全局路径，验证了路径搜索阶段对模态切换与可行性的有效建模能力。

* 后端轨迹优化器实验

<p align="center"><img src="document/exp2.jpg" width="80%"></p>

> 实验结果表明，所提出的分段轨迹优化方法能够在保持路径结构的同时生成平滑、连续、满足动力学约束的可执行轨迹。

* 实车部署实验

<p align="center"><img src="document/real.png" width="80%"></p>

> 在真实机器人平台上的部署实验进一步验证了该规划框架在实际系统中的可行性与稳定性，实现了从全局规划到真实执行的闭环验证。

</details>