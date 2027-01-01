# Instances_Two_sided_ALBP1

## 1. Type-I two-sided assembly line balancing problem

This project contains the instances utilized in [1–8], stored in the `Instances` folder. The objective is to minimize the number of mated-stations and/or the number of stations under a given cycle time. The set includes many benchmark cases used in published studies.

## 2. Cost-oriented two-sided assembly line balancing problem with a given cycle time

The cost-oriented instances utilized in [9] are stored in the `Instances_Cost_TALBP1` folder. Their task times, cycle times, and precedence data correspond to the base instances in `Instances`; the cost files additionally provide station costs, mated-station costs, tool counts, and related cost parameters. The objective is to minimize the total cost for the specified cycle time.

## 3. Computational results for enhanced exact and heuristic methods

The computational results reported in [8] are archived in `Results in 10.1007s11081-025-10067-0.zip`. The archive contains:

- `Comparative results/`: Excel workbooks comparing mathematical models, branch-bound-and-remember methods, published methods, and newly developed methods.
- `Detailed results/`: text files with detailed results for the tested algorithms and models, including runs under different time limits.

## 4. Type-I two-sided assembly line balancing problem with multiple constraints

The multi-constraint instances utilized in [10] are stored in the `Instances_Multiple_Constraints` folder. Each file keeps the task times, cycle time, task directions, and precedence relations of the corresponding base instance in `Instances`, and adds positional constraints, positive zoning constraints, negative zoning constraints, and synchronism constraints. The constraints are defined for each problem family (P9, P12, P16, P24, P65, P148, and P205) and are therefore shared by every cycle-time instance of that family. The folder contains 59 files, named in the same way as the `Instances` folder, for example `P9_7.txt`.

The added fields use the same tagged layout as the base instances:

- `<positional constraints>`: each line is `task,station`, meaning that the task must be assigned to the given mated-station.
- `<positive zoning constraints>`: each line lists the tasks that must be assigned to the same station.
- `<negative zoning constraints>`: each line is `task_i,task_j`, meaning that the two tasks must not be assigned to the same mated-station.
- `<synchronism constraints>`: each line is `task_i,task_j`, meaning that the two tasks must be processed synchronously on opposite sides of the same mated-station.

## 5. Type-I mixed-model two-sided assembly line balancing problem

The mixed-model instances utilized in [11] are stored in the `Instances_Mixed_Model` folder. Each file keeps the task directions and precedence relations of the corresponding problem family in `Instances`, and replaces the single-model task times with the model-specific task times of the mixed-model benchmarks. The folder contains 51 files. The cycle times follow Table 3 of [11]:

- P9: 4, 5, 6
- P12: 5, 6, 7, 8
- P16: 15, 16, 18, 19, 21, 22
- P24: 20, 24, 25, 30, 35, 40
- P65: 326, 381, 435, 490, 544
- P148: 204, 255, 306, 357, 408, 459, 510
- P205: 1133, 1322, 1510, 1699, 1888, 2077, 2266, 2454, 2643, 2832

P9, P12, P16, P24, P65 and P148 use the mixed-model task times of Özcan and Toklu [12] and keep the `P{tasks}_{cycle}.txt` naming, for example `P9_4.txt`. P205 has two task-time sets, taken from Yuan, Zhang, Shao and Jiang [13] and Delice, Kızılkaya Aydoğan, Özcan and İlkay [14]. Those files add the first author’s surname, for example `P205_1133_Yuan.txt` and `P205_1133_Delice.txt`.

The mixed-model files add `<number of models>` and store one task-time row per task, with one column for each model. All models are assumed to have the same production proportion. A task time of `0` means that the model does not process that task.

## 6. Stochastic two-sided assembly line balancing problem

The stochastic instances utilized in [15] are stored in the `Instances_Stochastic` folder. Task times are independent and normally distributed. The mean of each task is the original deterministic task time, and the task variances are those of the STALBP data set generated as described in [15]: low variances lie in \([0,(t_i/4)^2]\) and high variances lie in \([0,(t_i/2)^2]\). Three chance-constraint levels are used: \(\alpha\in\{0.90,0.95,0.975\}\), with corresponding \(z_\alpha\) values of 1.28, 1.645, and 1.96. The folder contains 210 files. The cycle times follow Tables 1–4 of [15]:

- P9: 5, 6
- P12: 5, 6, 7, 8
- P16: 16, 19, 22
- P24: 20, 25, 30, 35, 40
- P65: 326, 381, 435, 490, 544
- P148: 255, 306, 357, 408, 459, 510
- P205: 1133, 1322, 1510, 1699, 1888, 2077, 2266, 2454, 2643, 2832

Each file is named `P{tasks}_{cycle}_{low|high}_{alpha}.txt`, for example `P9_5_low_0.90.txt` and `P148_255_high_0.975.txt`. The files keep the task directions of the corresponding problem family and store one task-time row per task as `task mean variance`. The P65 files keep the precedence relation `50,65` of the stochastic source data.

## 7. Cost-oriented two-sided assembly line balancing problem of Roshani et al.

The cost-oriented instances utilized in [16] are stored in the `Instances_Cost_TALBP1_Roshani` folder. This set is distinct from `Instances_Cost_TALBP1`, which stores the tool-and-salary cost data of [9]. In [16], each task has a wage rate, the wage of a station is the maximum wage of the tasks assigned to that station, and that wage is paid for the full cycle time. The total cost per product also includes a transportation cost for each mated-station and a machinery cost for each single station. The folder contains 70 files. Task times, task directions, and precedence relations are taken from the corresponding problem family in `Instances`. P148 already stores the modified task times of tasks 79 and 108 used in [16]. The wage rates are those of Appendix A1–A7 in [16]. The cycle times follow Tables 3 and 4 of [16]:

- P9: 3, 4, 5, 6
- P12: 4, 5, 6, 7, 8
- P16: 15, 16, 18, 19, 20, 21, 22
- P24: 18, 20, 24, 25, 30, 35, 40
- P65: 326, 381, 423, 461, 490, 544, 594, 669
- P148: 204, 255, 320, 357, 394, 425, 459, 510, 560, 615, 710
- P205: 1050, 1158, 1322, 1430, 1550, 1699, 1888, 2020, 2345, 2587, 2763, 2898

For the small problems P9, P12 and P16, Table 3 of [16] uses two mated-station cost settings. The station cost is 20 in both settings, and the mated-station cost is 25 or 10. Those files are named `P{tasks}_{cycle}_msc25.txt` and `P{tasks}_{cycle}_msc10.txt`, for example `P9_3_msc25.txt` and `P9_3_msc10.txt`. For the medium and large problems P24, P65, P148 and P205, the station cost is 500 and the mated-station cost is 800. Those files keep the `P{tasks}_{cycle}.txt` naming, for example `P24_18.txt`.

The files add `<station cost>`, `<mated_station cost>` and `<wage rate>`. Each wage-rate line is `task wage`.

## References

[1] Zixiang Li, Qiuhua Tang, Liping Zhang. Two-sided assembly line balancing problem of type I: Improvements, a simple algorithm and a comprehensive study. *Computers & Operations Research*, 2017, 79: 78–93.

[2] Qiuhua Tang, Zixiang Li, Liping Zhang, Xiaojun Cao, Shuangmei Zhang. Balancing two-sided assembly line using particle swarm optimization algorithm. *International Journal of Advancements in Computing Technology*, 2014, 6(2): 136–144.

[3] Qiuhua Tang, Zixiang Li, Liping Zhang, Christodoulos A. Floudas. A hybrid particle swarm optimization algorithm for large-sized two-sided assembly line balancing problem. *ICIC Express Letters*, 2014: 1–12.

[4] Zixiang Li, Qiuhua Tang, Liping Zhang, Jin Hu. Balancing two-sided assembly line with a simple and effective iterated local search algorithm. *ICIC Express Letters*, 2015, 9: 1–7.

[5] Yi Wu, Qiuhua Tang, Liping Zhang, Zixiang Li, Xiaojun Cao. Solving two-sided assembly line balancing problem via gravitational search algorithm. *Applied Mechanics and Materials*, 2015, 697: 450–455.

[6] 李梓响, 唐秋华, 张利平, 郑鹏. 求解第Ⅰ类双边装配线平衡问题的改进离散人工蜂群算法. 计算机集成制造系统, 2016, 22(04): 974–982.

[7] Zixiang Li, Ibrahim Kucukkoc, Zikai Zhang. Branch, bound and remember algorithm for two-sided assembly line balancing problem. *European Journal of Operational Research*, 2020, 284: 896–905.

[8] Zixiang Li, Ibrahim Kucukkoc, Yuxin Liu, Zikai Zhang, Liping Zhang. Enhanced exact and heuristic methods for the type-I two-sided assembly line balancing problem. *Optimization and Engineering*, 2026, 27(2): 1611–1656. DOI: [10.1007/s11081-025-10067-0](https://doi.org/10.1007/s11081-025-10067-0).

[9] Zixiang Li, Sadegh Niroomand, Ibrahim Kucukkoc. Mathematical formulation and meta-heuristic algorithms for cost-oriented two-sided assembly line balancing problem. In *Proceedings of the 11th International Symposium on Intelligent Manufacturing and Service Systems (IMSS’21)*, Sakarya University, Sakarya, Turkey, 2021: 98–107.

[10] Qiuhua Tang, Zixiang Li, Liping Zhang, Christodoulos A. Floudas, Xiaojun Cao. Effective hybrid teaching-learning-based optimization algorithm for balancing two-sided assembly lines with multiple constraints. *Chinese Journal of Mechanical Engineering*, 2015, 28(5): 1067–1079. DOI: [10.3901/CJME.2015.0630.084](https://doi.org/10.3901/CJME.2015.0630.084).

[11] Zixiang Li, Mukund Nilakantan Janardhanan, Qiuhua Tang, Peter Nielsen. Local search methods for type I mixed-model two-sided assembly line balancing problems. *Memetic Computing*, 2021, 13(1): 111–130. DOI: [10.1007/s12293-020-00319-0](https://doi.org/10.1007/s12293-020-00319-0).

[12] Uğur Özcan, Bilal Toklu. Balancing of mixed-model two-sided assembly lines. *Computers & Industrial Engineering*, 2009, 57(1): 217–227. DOI: [10.1016/j.cie.2008.11.012](https://doi.org/10.1016/j.cie.2008.11.012).

[13] Biao Yuan, Chaoyong Zhang, Xinyu Shao, Zhibin Jiang. An effective hybrid honey bee mating optimization algorithm for balancing mixed-model two-sided assembly lines. *Computers & Operations Research*, 2015, 53: 32–41. DOI: [10.1016/j.cor.2014.07.011](https://doi.org/10.1016/j.cor.2014.07.011).

[14] Yılmaz Delice, Emel Kızılkaya Aydoğan, Uğur Özcan, Mehmet Sıtkı İlkay. A modified particle swarm optimization algorithm to mixed-model two-sided assembly line balancing. *Journal of Intelligent Manufacturing*, 2017, 28: 23–36. DOI: [10.1007/s10845-014-0959-7](https://doi.org/10.1007/s10845-014-0959-7).

[15] Uğur Özcan. Balancing stochastic two-sided assembly lines: A chance-constrained, piecewise-linear, mixed integer program and a simulated annealing algorithm. *European Journal of Operational Research*, 2010, 205(1): 81–97. DOI: [10.1016/j.ejor.2009.11.033](https://doi.org/10.1016/j.ejor.2009.11.033).

[16] Abdolreza Roshani, Parviz Fattahi, Abdolhassan Roshani, Mohsen Salehi, Arezoo Roshani. Cost-oriented two-sided assembly line balancing problem: A simulated annealing approach. *International Journal of Computer Integrated Manufacturing*, 2012, 25(8): 689–715. DOI: [10.1080/0951192X.2012.664786](https://doi.org/10.1080/0951192X.2012.664786).

The other instances for the assembly/disassembly line balancing problem in papers by our team are accessible on GitHub at [https://github.com/zixiangliwust?tab=repositories](https://github.com/zixiangliwust?tab=repositories).

---

## Document Index

- [Descriptions of instance set (DOCX)](Descriptions%20of%20instance%20set.docx) — original instance-set description
- [Instances/](Instances/) — type-I two-sided assembly line balancing instances
- [Instances_Cost_TALBP1/](Instances_Cost_TALBP1/) — cost-oriented instances with a given cycle time
- [Instances_Multiple_Constraints/](Instances_Multiple_Constraints/) — type-I instances with positional, zoning, and synchronism constraints
- [Instances_Mixed_Model/](Instances_Mixed_Model/) — type-I mixed-model two-sided instances
- [Instances_Stochastic/](Instances_Stochastic/) — stochastic two-sided instances with low/high variances and chance-constraint levels
- [Instances_Cost_TALBP1_Roshani/](Instances_Cost_TALBP1_Roshani/) — Roshani cost-oriented instances with task wage rates
- [CHANGELOG.md](CHANGELOG.md) — version history and changelog
- [VERSION](VERSION) — current version
- [LICENSE](LICENSE) — license

**Maintainer:** IISO Team ｜ **Version:** 1.6.0 ｜ **Last Updated:** 2027-01-02
