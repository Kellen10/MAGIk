# MAGIk

MAGIk (Minimizing Active Sensors using a modified Genetic Algorithm with Improved Mutation for k-Coverage and Connectivity) is a Python implementation of the algorithm from our ICMU 2025 paper. You start with a wireless sensor network where sensors were dropped at random, so many of them overlap. MAGIk picks which sensors to switch off so that every point in the region is still covered by at least k sensors and the active sensors still form one connected network. Fewer active sensors means less energy spent and a longer-lived network.

Kellen K. O'Rourke (Pomona College) and Habib M. Ammari (WiSeMAN Research Center, Texas A&M International University)

![Active sensors before and after running MAGIk](images/before_after.png)

## How it works

MAGIk is a genetic algorithm with two changes from the usual setup. It only keeps one best solution, and it replaces that solution the moment a mutant beats it, even in the middle of a generation, so every later mutant starts from the newest best. Each generation tries 10 * ceil(ln n) mutants for n sensors.

The mutation rate starts at 5% of the sensors and drops by 1% every 5 generations. When it hits zero the run stops, so a run is always 25 generations. Early on the big mutations explore; later ones make small fixes. Mutation is also capped so that fewer than half of the flips in a step can turn a sensor on, and the rest turn active sensors off, which pushes the search toward fewer sensors.

Each candidate is scored as a weighted sum:

| Term | What it measures | Weight |
|---|---|---|
| k-coverage rate | coverage summed over grid points, each point capped at k, divided by k times the area | 0.52 |
| Connectivity | share of active sensors reachable by DFS from one active sensor | 0.47 |
| Inactivity | share of sensors that are off | 1.0 |

If coverage or connectivity is exactly 1.0, that term is multiplied by 100. A solution that meets both requirements always outscores one that doesn't, however few sensors the second one uses. The best possible score is just under 100. The initial random deployment is regenerated until it already meets both requirements.

## Running it

```bash
pip install numpy matplotlib scienceplots
python MAGIk.py
python MAGIk_graphs.py
```

`MAGIk.py` runs every experiment from the paper as soon as it is imported (several region sizes, k values, and sensing and communication ranges, each repeated 10 times), so expect a long run. To try one case, remove the test block at the bottom and call `main(k, num_sensors, sensing_range, com_range, (w, h))`, for example `main(3, 300, 15, 30, (100, 100))`. It returns the number of active sensors. `MAGIk_graphs.py` redraws the paper's figures from recorded run data and is the only script that needs `scienceplots`.

## Results

In every configuration we compared against GAMA, MAGIk ended with fewer active sensors on average. For example, in a 150 x 150 region with 500 sensors and k = 2, it kept about 84 sensors on where GAMA kept 125. It also gets there faster: 25 generations against GAMA's average of about 28, and O(n² log n) time against GAMA's O(n²√n). Short communication ranges cost extra sensors when k is small, but that gap mostly goes away by k = 5, since the denser layout is already connected.

![MAGIk vs GAMA active sensor counts](images/comparison_results.png)

## Paper

O'Rourke, K. K., & Ammari, H. M. MAGIk: Minimizing Active Sensors Using Modified Genetic Algorithm With Improved Mutation for k-Coverage and Connectivity. ICMU 2025. [IEEE Xplore](https://ieeexplore.ieee.org/document/11219136)

This work builds on GAMA: Zaidi, S. F., Gutama, K. W., & Ammari, H. M. (2023). GAMA: Genetic Algorithm for k-Coverage and Connectivity with Minimum Sensor Activation in Wireless Sensor Networks. Proc. 16th Intl. Conf. on Combinatorial Optimization and Applications, pp. 239-251.

Funded by NSF grant 2244594. Travel to ICMU 2025 was supported by a CRA REU Travel Grant (NSF-funded).
