# Operating Systems Algorithms Simulator

A Java command-line program that runs classic operating system algorithms on the numbers you enter and compares the results.

## What it simulates

**CPU scheduling:** First-Come First-Served, Shortest Job First (preemptive and non-preemptive) and Round Robin with your choice of time quantum. For each one you get a Gantt chart, waiting and turnaround times, and a comparison of the averages.

**Deadlock avoidance (Banker's algorithm):** works out the Need matrix, finds a safe sequence, and checks whether a new resource request can be granted safely.

**Page replacement:** FIFO, LRU and Optimal, with the memory frames after every reference, total page faults, and hit and miss ratios.

## Run it

You need JDK 8 or later.

```bash
git clone https://github.com/Athbba/os-algorithms-simulator.git
cd os-algorithms-simulator
javac *.java
java Main
```

## Example

Choose **3** (page replacement), enter **3** frames and this reference string:

```text
7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 1 7 0 1
```

The program shows each step, then compares the algorithms:

```text
| Algorithm      | Page Faults  | Hit Ratio   | Miss Ratio  |
+----------------+--------------+-------------+-------------+
| FIFO           | 15           | 0.25        | 0.75        |
| Optimal        | 9            | 0.55        | 0.45        |
| LRU            | 12           | 0.40        | 0.60        |
```
