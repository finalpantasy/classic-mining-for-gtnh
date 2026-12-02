# Classic Mining for GTNH

An experimental ore-generation companion for GTNH 2.9.0-RC-2 on Minecraft 1.7.10. It adds small finds, geological deposits, and rare industrial bodies while leaving GTNH's tools, machines, travel, and automation in place.

![Before-and-after ore map for the same GTNH region using stock generation and Classic Mining](reports/science6-map/before-after-ore-map.png)

This is a data visualization of pre-mining block exports from the same seed and coordinates across 18 × 18 chunks. It describes one sampled region; it is not a gameplay screenshot or an all-seed balance guarantee.

## Download and install

The current experimental alpha is [v0.1.0-alpha.6](https://github.com/finalpantasy/classic-mining-for-gtnh/releases/tag/v0.1.0-alpha.6). The jar's internal mod version is 0.1.0; the alpha suffix identifies algorithm 6. This build was tested with GTNH 2.9.0-RC-2 and GregTech 5.09.54.205.

1. Create a separate GTNH 2.9.0-RC-2 instance with no existing world.
2. Put the release's main jar in that instance's mods folder. Install the same jar on a dedicated server when using one.
3. Create a fresh world. Leave the generator enabled and keep its settings fixed after world creation.

Do not install a QA jar in a player instance. Worlds are tied to their matching algorithm and profile; migration and retrogen are not provided. Keep the matching jar for each world. Use a new world when trying a different algorithm or profile.

## What the measurements cover

The reports include before-and-after maps, native mining and processing tests, and the generator's scientific rationale and limits. Drill figures measure collected drops through native furnace recipes; they do not predict full-factory throughput or human playtime. Survival balance, rare-planet supply, and scanner presentation remain open.

- [Experiment and formulas](EXPERIMENT.md)
- [Research and limits](RESEARCH_AND_LIMITS.md)
- [Scanner compatibility](SCANNER_COMPATIBILITY.md)
- [Release evidence](https://github.com/finalpantasy/classic-mining-for-gtnh/releases/tag/v0.1.0-alpha.6)

## Compatibility and rights

This is an independent GTNH companion, not an official GTNH release. No open-source license has been selected; public source availability does not grant reuse rights. Third-party dependencies remain under their own licenses. See [RIGHTS.md](RIGHTS.md).
