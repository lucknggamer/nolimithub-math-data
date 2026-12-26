# NolimitHub game math dataset

[Download the JSON](https://nolimithub.app/data/nolimit-math-index.json) · [Methodology and corrections](https://nolimithub.app/editorial-policy/#corrections) · [How to read RTP](https://nolimithub.app/rtp-guide/)

The 2026-12-26 edition lists 148 Nolimit City games. It includes 143 demo entries and five locked previews. There are per-tier return figures for 121 games. This is a snapshot of published game data. Availability and math variants can differ by operator and region.

## Reading the file

Use the stable game slug to join editions. Each record links to the studio page and the corresponding guide. The data comes from studio game pages and rules shown in the official demo.

- The release date of an upcoming title is provisional. Check is_upcoming before counting playable titles.
- rtp_pct is the theoretical long-run return as a percentage. Separate base and bonus shares are included when available. Check rtp_split_status before using them: only published splits add up to the total.
- max_win_x is a multiplier of the base stake. max_win_probability gives the reported probability denominator, or null when the studio does not publish one or its sources conflict.
- bonus_buy_tiers covers optional features. cost_x is a multiple of the stake. The return can be a single value, a range, or a value specific to a win cap. delta_vs_base_pct is measured in percentage points.
- A null value, TBA or a missing optional field means the number is unavailable. Goat Hunters, Dick Of Destiny, Cereal and A Game have no published RTP or maximum win yet.

Theoretical returns do not predict an individual session. Demo credits have no cash value.

## Changes in this edition

- Maximum win odds are now null for 37 games because the studio game pages do not confirm the earlier values.
- The base and bonus RTP splits for Jingle Balls and Ugliest Catch were wrong and are now null.
- Owls now lists Bonus Buy as available.
- The file adds rtp_split_status, field definitions, a changelog and a citation line.

## Attribution and feedback

Credit [NolimitHub](https://nolimithub.app/) and link to the edition used. The dataset is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Game names and trademarks belong to their respective owners. No game software or artwork is included.

Send corrections with the title, field and source to editorial@nolimithub.app. NolimitHub is an independent publication and discloses its commercial partnership with Rainbet [on the website](https://nolimithub.app/disclaimer/#affiliate).
