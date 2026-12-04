# SDG Attributes: A Sustainability Index for Brazilian Ports

**Interactive implementation of the peer-reviewed framework published in *Marine Policy* (2025): 84 indicators, 20 thematic dimensions, 8 SDGs, scored 0 to 3**

[![Paper DOI](https://img.shields.io/badge/Paper-10.1016%2Fj.marpol.2025.106841-blue)](https://doi.org/10.1016/j.marpol.2025.106841)
[![Software DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20708457.svg)](https://doi.org/10.5281/zenodo.20708457)
[![Live app](https://img.shields.io/badge/Live-SDG%20Port%20Hub-2ea44f)](https://sdg-port-hub-sable.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

<p align="center">
  <img src="docs/gallery/shot_hero.png" width="820" alt="SDG Attributes web tool: indicators reference and simulation tool">
</p>

## What this is

A web tool that lets port managers, regulators and researchers apply the SDG Attributes framework: browse the 84 indicators with their scoring criteria, score a port, and read the result by SDG and thematic dimension. The framework was developed at the Federal University of Maranhão with Erasmus University Rotterdam and applied to six major Brazilian ports that together handle about 30% of the country's cargo throughput. In 2026 it received 1st Place, Academic Production, at the Porto do Itaqui Prize (Inova Itaqui, EMAP port authority with FAPEMA), and it is the framework adopted for the national update of Brazil's port environmental performance index (IDA/ANTAQ).

> Cunha, D. R., Costa, M. D. C., Oliveira, C. B. M., & Pereira, N. N. (2025). SDG attributes: A sustainability assessment framework for Brazilian ports. *Marine Policy*, 181, 106841. https://doi.org/10.1016/j.marpol.2025.106841

## How the model works

Each port is scored across 84 indicators on a 0 to 3 scale; the maximum score is 252.

| Score | Meaning |
|---|---|
| 0 | No evidence of action |
| 1 | Initial actions (pilot stage, not yet integrated) |
| 2 | Consolidated measures (operationally integrated) |
| 3 | Best practices (systematic implementation, international benchmarks) |

| SDG | Theme | Indicators | Max score |
|---|---|---|---|
| SDG 7 | Affordable and Clean Energy | 14 | 42 |
| SDG 8 | Decent Work and Economic Growth | 17 | 51 |
| SDG 9 | Industry, Innovation and Infrastructure | 12 | 36 |
| SDG 11 | Sustainable Cities and Communities | 7 | 21 |
| SDG 12 | Responsible Consumption and Production | 8 | 24 |
| SDG 13 | Climate Action | 8 | 24 |
| SDG 14 | Life Below Water | 8 | 24 |
| SDG 17 | Partnerships for the Goals | 10 | 30 |

## Gallery

| The app | Indicators per SDG |
|---|---|
| <img src="docs/gallery/shot_hero.png" width="420"> | <img src="docs/gallery/fig02_indicators_per_sdg.png" width="420"> |

## Features

- **Indicators reference**: all 84 indicators grouped by SDG and thematic dimension, with the scoring criteria for each level.
- **Simulation tool**: select a score for each indicator and get an overall assessment with visual breakdowns by SDG.

## Repository map

This repository is the citable record of the framework (metadata, licence, citation). The application source code lives in [sdg_port_hub](https://github.com/darlianecunha/sdg_port_hub) (React and TypeScript) and is deployed at [sdg-port-hub-sable.vercel.app](https://sdg-port-hub-sable.vercel.app).

| Path | Content |
|---|---|
| `README.md` | This description of the framework |
| `CITATION.cff` | Citation metadata for the software and the article |
| `docs/gallery/` | Figures used in this README |

## Related projects

- [Mapping ESG evolution in Brazilian ports](https://doi.org/10.1016/j.marpol.2026.107287) (*Marine Policy*, 2026): text mining of 87 port sustainability reports, the disclosure side of the same research line
- [maritimeco2](https://github.com/darlianecunha/maritimeco2): OPS-avoidable at-berth CO₂, the SDG 13 side of the framework in practice
- [brazilportdata.com](https://www.brazilportdata.com): hub of Brazilian port data projects

## How to cite

Please cite both the article and the software. Metadata in [`CITATION.cff`](CITATION.cff).

```bibtex
@article{cunha2025sdg,
  title   = {SDG attributes: A sustainability assessment framework for Brazilian ports},
  author  = {Cunha, Darliane Ribeiro and Costa, Markus Dannyllo Carneiro and Oliveira, Cl{\'o}vis B{\'o}sco Mendon{\c{c}}a and Pereira, Newton Narciso},
  journal = {Marine Policy},
  volume  = {181},
  pages   = {106841},
  year    = {2025},
  doi     = {10.1016/j.marpol.2025.106841}
}

@software{cunha2026sdgattributes,
  author    = {Cunha, Darliane Ribeiro},
  title     = {SDG Attributes: a sustainability assessment framework for Brazilian ports (web tool)},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.20708457}
}
```

## Author and licence

**Darliane Ribeiro Cunha, PhD**, Full Professor, Federal University of Maranhão (UFMA); Postdoctoral Researcher, Erasmus University Rotterdam (2024–2025). [ribeirocunha.com](https://ribeirocunha.com) · [ORCID 0000-0003-2548-1237](https://orcid.org/0000-0003-2548-1237)

[MIT](LICENSE).
