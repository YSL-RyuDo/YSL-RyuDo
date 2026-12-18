[![Young-Sang Lee — C++ Game Servers / Unity](https://raw.githubusercontent.com/YSL-RyuDo/YSL-RyuDo/main/assets/multiplayer.svg)](https://ysl-ryudo.github.io/en/)

**English** · [한국어](https://github.com/YSL-RyuDo/YSL-RyuDo/blob/main/README.ko.md) · [日本語](https://github.com/YSL-RyuDo/YSL-RyuDo/blob/main/README.ja.md)　 • 　[Portfolio](https://ysl-ryudo.github.io/en/) · [Résumé](https://ysl-ryudo.github.io/en/resume/) · [YouTube](https://www.youtube.com/@%EC%9D%B4%EC%98%81%EC%83%81-e1q)

I write C++ game servers and build the Unity clients that talk to them. I’m an M.S. student at Hongik University’s [GCT Lab](https://www.gctlab-hongik.ac.kr/).

## Multiplayer games

<table>
<tr>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/en/work/vector/"><img src="https://ysl-ryudo.github.io/assets/gameplay/vais-practice.webp" alt="CodeName VAIS gameplay" width="100%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/CodeNameVAIS">CodeName VAIS</a></strong><br>
<a href="https://ysl-ryudo.github.io/en/work/vector/#reconnect-stages">Restoring a six-player match after a disconnect</a><br>
<a href="https://github.com/YSL-RyuDo/ProjectVectorServerPublic">C++ server</a> · <a href="https://github.com/YSL-RyuDo/projectVector">Unity client</a> · <a href="https://www.youtube.com/watch?v=WqRBn-yWVdo">Video</a>
</td>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/en/work/bnb/"><img src="https://ysl-ryudo.github.io/assets/gameplay/slapsquad-combat.webp" alt="Slap Squad gameplay" width="100%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/SlapSquad">Slap Squad</a></strong><br>
<a href="https://ysl-ryudo.github.io/en/work/bnb/#confirmed-shop-ui">Seven weapons and a shop that waits for the server</a><br>
<a href="https://github.com/YSL-RyuDo/SlapSquadServer">C++ server</a> · <a href="https://github.com/YSL-RyuDo/SlapSquad">Unity client</a> · <a href="https://www.youtube.com/watch?v=1LMGsY_qY_8">Video</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/en/work/magicwar/"><img src="https://ysl-ryudo.github.io/assets/gameplay/arcana-deck.webp" alt="Arcana Duel spell deck" width="33%"><img src="https://ysl-ryudo.github.io/assets/gameplay/arcana-combat.webp" alt="Arcana Duel combat" width="33%"><img src="https://ysl-ryudo.github.io/assets/evidence/arcana-deck-after.webp" alt="Arcana Duel deck edit" width="33%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/ArcanaDuel">Arcana Duel</a></strong><br>
<a href="https://ysl-ryudo.github.io/en/work/magicwar/#db-worker">Spell decks and a separate worker for database requests</a><br>
<a href="https://github.com/YSL-RyuDo/ArcanaDuelServerPublic">C++ server</a> · <a href="https://github.com/YSL-RyuDo/ArcanaDuelClient">Unity client</a> · <a href="https://www.youtube.com/watch?v=MJo1y09kzd4">Video</a>
</td>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/en/work/dumbguys/"><img src="https://ysl-ryudo.github.io/assets/gameplay/dumbguys-movement.webp" alt="DumbGuys gameplay" width="100%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/DumbGuys">DumbGuys</a></strong><br>
<a href="https://ysl-ryudo.github.io/en/work/dumbguys/">Getting both players into the same match</a><br>
<a href="https://github.com/YSL-RyuDo/DumbGuysServerPublic">C++ server</a> · <a href="https://github.com/YSL-RyuDo/DumbGuys">Unity client</a> · <a href="https://www.youtube.com/watch?v=Z4tffAvRjJs">Video</a>
</td>
</tr>
</table>

In CodeName VAIS, I tested reconnects by dropping one player from a six-player match. When they came back, I checked their ID, health and position, the other five players and the round phase. Here’s the [reconnect code](https://github.com/YSL-RyuDo/ProjectVectorServerPublic/blob/main/ProjectVectorServer/ProjectVectorServer/ReconnectService.inl) and the [integration test](https://github.com/YSL-RyuDo/ProjectVectorServerPublic/blob/main/Tests/ReconnectIntegration.py).

Other projects　[DeathGuider](https://ysl-ryudo.github.io/en/work/deathguider/) · [Cylinder](https://ysl-ryudo.github.io/en/work/cylinder/) · [RE:BOUND](https://ysl-ryudo.github.io/en/work/rebound/) · [Moonlit Hotel](https://ysl-ryudo.github.io/en/work/moonlit/) · [PitchLab](https://ysl-ryudo.github.io/en/work/pitchlab/)

## Research

The CISC-W paper grew out of a question we had while building Slap Squad. What would happen if item prices changed with demand? I simulated 30 days of purchases by 400 players, then repeated the experiment 20 times.

| Venue | Study | Materials |
| --- | --- | --- |
| [ICEA 2026](https://github.com/YSL-RyuDo/ICEA2026ModProvenanceResearch) | [Tracing a game mod back to multiple sources](https://ysl-ryudo.github.io/en/research/mod/) | [PDF](https://github.com/YSL-RyuDo/ICEA2026ModProvenanceResearch/blob/main/paper/icea-2026-paper.pdf) · [Slides](https://github.com/YSL-RyuDo/ICEA2026ModProvenanceResearch/blob/main/presentation/icea-2026-en.pptx) |
| [KSAVS 2026](https://github.com/YSL-RyuDo/KSAVS2026SoftwareProvenanceSurvey) | [Comparing five ways to identify software components](https://ysl-ryudo.github.io/en/research/ksavs/) | [PDF](https://github.com/YSL-RyuDo/KSAVS2026SoftwareProvenanceSurvey/blob/main/paper/ksavs-2026-paper.pdf) · [Slides](https://github.com/YSL-RyuDo/KSAVS2026SoftwareProvenanceSurvey/blob/main/presentation/ksavs-2026-ko.pptx) |
| [WISA 2026](https://github.com/YSL-RyuDo/WISA2026GameAssetVerification) | [Verifying game images with C2PA and perceptual hashes](https://ysl-ryudo.github.io/en/research/wisa/) | [PDF](https://github.com/YSL-RyuDo/WISA2026GameAssetVerification/blob/main/paper/WISA_2026_paper.pdf) · [Poster](https://github.com/YSL-RyuDo/WISA2026GameAssetVerification/blob/main/paper/WISA_2026_poster.pdf) |
| [CISC-W 2025](https://github.com/YSL-RyuDo/CISCW2025GameEconomy) | [How item pricing changes spending in Slap Squad](https://ysl-ryudo.github.io/en/research/cisc/) | [PDF](https://github.com/YSL-RyuDo/CISCW2025GameEconomy/blob/main/paper/cisc-w-2025-paper.pdf) · [Poster](https://github.com/YSL-RyuDo/CISCW2025GameEconomy/blob/main/paper/cisc-w-2025-poster.pdf) |
## Teaching and talks

In 2025 I led O2CUBE’s C and computer architecture study group. I also organized the first I2P CON with I2P and O2CUBE, where I spoke about the Slap Squad pricing experiment.

[Designing Game Economies with Data](https://www.youtube.com/watch?v=oq_e0TAwvJg) · [All eight talks](https://www.youtube.com/playlist?list=PLasCP_DA1SqCpSkwDldbMDsLXMayEEKgu)

<details>
<summary>Education · Hongik University, Sejong Campus</summary>

- Sep 2026 – present · M.S. student, Department of Games (Engineering)
- Mar 2025 – Aug 2026 · Undergraduate researcher, Game Software
- 2021 – Aug 2026 · Bachelor’s degree in Game Software

</details>
