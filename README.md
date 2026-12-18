# Life-Sim Genealogy, Trait & Challenge Reference Dataset

Structured, citation-backed reference tables of **77 traits**, **47 aspirations**, **35 death causes**, **8 life stages**, **27 worlds**, **45 legacy challenge templates**, and **65 household directory entries** (last verified patch: `1.130.60`).

> **Interactive Workbench:** Open **[HeirloomTree](https://tree.cleartoolhub.com)** to inspect local `.save` files in-browser (zero server upload), export GEDCOM trees, and generate 4K dynasty posters.

## Disclaimer & Scope

This repository contains **independent factual metadata and numeric ID mappings only**. It does not host game assets, portraits, copyrighted scripts, or proprietary `.save` files. HeirloomTree is an independent companion utility and is not affiliated with or endorsed by Electronic Arts or Maxis.

## Files

| File | Records | Description |
| --- | ---: | --- |
| `data/traits.{json,csv}` | 77 | Trait IDs, labels, categories, pack codes, and numeric tuning IDs |
| `data/aspirations.{json,csv}` | 47 | Aspiration IDs, labels, categories, and pack codes |
| `data/deaths.{json,csv}` | 35 | Death type IDs, labels, categories, and numeric IDs |
| `data/life-stages.{json,csv}` | 8 | Life stage enumeration codes and labels |
| `data/worlds.{json,csv}` | 27 | World slugs, pack labels, and release years |
| `data/challenges.{json,csv}` | 45 | Community legacy challenge template index |
| `data/premade-families.{json,csv}` | 65 | Premade household index (metadata counts only) |

## Sample Preview (Worlds)

| Slug | Name | Pack | Year |
| --- | --- | --- | --- |
| willow-creek | Willow Creek | BASE | 2014 |
| oasis-springs | Oasis Springs | BASE | 2014 |
| newcrest | Newcrest | BASE | 2015 |
| windenburg | Windenburg | EP02 | 2015 |
| san-myshuno | San Myshuno | EP03 | 2016 |
| forgotten-hollow | Forgotten Hollow | GP04 | 2017 |
| brindleton-bay | Brindleton Bay | EP04 | 2017 |
| del-sol-valley | Del Sol Valley | EP06 | 2018 |

## Validation

```bash
npm test
```

## Links & License

- **Live Workbench:** [https://tree.cleartoolhub.com](https://tree.cleartoolhub.com)
- **Studio Hub:** [https://cleartoolhub.com](https://cleartoolhub.com)
- **License:** `CC-BY-4.0` (data) / `MIT` (validation script)
