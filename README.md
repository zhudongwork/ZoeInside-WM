<div align="center">

# ZoeInside-WM

**Geometry-Conditioned Multi-View World Modeling for Bimanual Manipulation**

Dong Zhu · Jinglun Zhu · Yue Sun · Ya Wang<br>
Zoellent Technology AI Lab

[**Technical report (PDF)**](./ZoeInside-WM.pdf) · [**TriWorldBench leaderboard**](https://www.triworldbench.com/#leaderboard) · [**Citation**](#citation)

</div>

**ZoeInside-WM is the only entry among 79 to rank in the top two for both Motion Quality and Temporal Consistency on [TriWorldBench](https://www.triworldbench.com/#leaderboard).** Our 2B-scale world model scored **71.23** overall, placing **6th** across 500 test episodes.

![Three synchronized camera views of manipulation sequences in simulation and on AgiBot G2 and YAM, each shown at two times.](./assets/predictions.png)

*Read down each column to see the same instant from the head and both wrists. In the YAM example, the orange object fills the right wrist view at 5 seconds. At 19 seconds, all three views show it in the blue bowl.*

## TriWorldBench results

| Official test result | Score | Rank out of 79 |
|:---|---:|---:|
| **TWB-Score** | **71.23** | **6th** |
| Motion Quality | 62.01 | **2nd** |
| ↳ Flow Score | 84.38 | **2nd** |
| Temporal Consistency | 86.70 | **2nd** |
| ↳ Photometric Smoothness | 92.64 | **2nd** |

The [official leaderboard](https://www.triworldbench.com/#leaderboard) combines 19 metrics across six categories. The table highlights two categories and one metric from each. Flow Score measures the strength and continuity of motion across the three streams. Photometric Smoothness measures how well appearance holds up between frames after accounting for motion. Scores and ranks were recorded on December 15, 2026.

## How the model works

When a gripper reaches for a stationary object, the object can grow to fill the wrist camera while barely moving in the head view. After the grasp, the opposite can happen. ZoeInside-WM uses the same action sequence for all cameras and projects robot motion into each camera’s coordinate system.

![Each camera is encoded separately. A shared 28-block video transformer attends across views. Actions modulate every block, and geometry enters before every fourth block.](./assets/architecture.png)

- **Three views, one prediction.** A frozen video autoencoder encodes each camera independently. Learned camera embeddings identify the view of each patch. A shared 28-block diffusion transformer attends to all three views together.
- **Two ways to represent motion.** Groups of four actions modulate every transformer block. A spatial adapter adds camera rays and projected robot features before every fourth block, giving each view its own geometric context.
- **From simulation to real robots.** We initialize the backbone from Cosmos-Predict2.5-2B and train on RoboTwin v2.1 demonstrations. For AgiBot G2 and YAM, we adapt the robot inputs and give extra weight to appearance and motion near grippers and manipulated objects.

The [technical report](./ZoeInside-WM.pdf) describes the training schedules, camera calibration, and ablations. It distinguishes official TriWorldBench test results from local WorldOracle validation measurements.

## Citation

```bibtex
@techreport{zhu2026zoeinsidewm,
  title       = {{ZoeInside-WM}: Geometry-Conditioned Multi-View World Modeling for Bimanual Manipulation},
  author      = {Zhu, Dong and Zhu, Jinglun and Sun, Yue and Wang, Ya},
  institution = {Zoellent Technology AI Lab},
  year        = {2026},
  url         = {https://github.com/zhudongwork/ZoeInside-WM}
}
```
