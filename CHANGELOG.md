# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.0] - 2027-01-02

### Added
- `Instances_Cost_TALBP1_Roshani/` — 70 cost-oriented two-sided instances from Roshani, Fattahi, Roshani, Salehi and Roshani (2012). Each file stores task wage rates, station cost, and mated-station cost. Small problems P9, P12 and P16 keep the two Table 3 mated-station cost settings and are named `P{tasks}_{cycle}_msc25.txt` and `P{tasks}_{cycle}_msc10.txt`. Medium and large problems use station cost 500 and mated-station cost 800, and are named `P{tasks}_{cycle}.txt`.
- README section and reference [16] for the Roshani cost-oriented instances.

## [1.5.0] - 2027-01-01

### Added
- `Instances_Stochastic/` — 210 stochastic two-sided instances from Özcan (2010). Each file stores normally distributed task times as mean and variance, uses the cycle times of Tables 1–4, and covers low/high variance levels and \(\alpha\in\{0.90,0.95,0.975\}\). Files are named `P{tasks}_{cycle}_{low|high}_{alpha}.txt`.
- README section and reference [15] for the stochastic instances.

## [1.4.0] - 2027-01-01

### Added
- `Instances_Mixed_Model/` — 51 type-I mixed-model two-sided instances from Li, Janardhanan, Tang and Nielsen (2021). P9–P148 keep the `P{tasks}_{cycle}.txt` naming. P205 files add the first-author surnames `Yuan` and `Delice` because the two papers provide different P205 task times.
- README section and references [11]–[14] for the mixed-model instances.

## [1.3.0] - 2027-01-01

### Added
- `Instances_Multiple_Constraints/` — 59 type-I two-sided instances with positional, positive zoning, negative zoning, and synchronism constraints from Tang, Li, Zhang, Floudas and Cao (2015). Each file extends the corresponding base instance in `Instances` and uses the same `P{tasks}_{cycle}.txt` naming.
- README section and reference [10] for the multi-constraint instances.

## [1.2.0] - 2026-12-26

### Added
- Updated README from `Descriptions of instance set.docx`, including the type-I and cost-oriented variants and references [1]–[9].
- Tracked `Descriptions of instance set.docx` as the source instance description.
- Added a document index entry for the DOCX description.

### Changed
- Corrected the reference order for the enhanced-methods paper [8] and cost-oriented conference paper [9].
- Clarified that cost instances extend corresponding base instances and that the computational results are stored in the tracked ZIP archive.

## [1.1.0] - 2026-10-21

### Changed
- Unified the instance file format across the entire dataset:
  - All `<tag>` header labels are now lowercased (e.g., `Precedence relations` -> `precedence relations`).
  - `number of mated-station` and `mated-station number` are consolidated to `number of mated-stations`; `number of stations` is left unchanged.
  - Every file now ends with exactly one `<end>` tag; trailing blank lines are removed while internal blank lines are preserved.
- Precedence relations (both the `i,j` and `i j 1` forms) and the task-time column layouts are intentionally left unchanged to keep downstream parsers compatible.


## [1.0.0] - 2026-10-12

### Added
- Unified project documentation: add CHANGELOG.md (this file) and a single-line VERSION, and append a documentation index to README.
