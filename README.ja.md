[![Young-Sang Lee — C++ Game Servers / Unity](https://raw.githubusercontent.com/YSL-RyuDo/YSL-RyuDo/main/assets/multiplayer.svg)](https://ysl-ryudo.github.io/ja/)

[English](https://github.com/YSL-RyuDo/YSL-RyuDo/blob/main/README.md) · [한국어](https://github.com/YSL-RyuDo/YSL-RyuDo/blob/main/README.ko.md) · **日本語**　 • 　[ポートフォリオ](https://ysl-ryudo.github.io/ja/) · [履歴書](https://ysl-ryudo.github.io/ja/resume/) · [YouTube](https://www.youtube.com/@%EC%9D%B4%EC%98%81%EC%83%81-e1q)

C++でゲームサーバーを、Unityでクライアントを開発しているイ・ヨンサンです。弘益大学校大学院ゲーム学科の修士課程に在籍し、[GCT Lab](https://www.gctlab-hongik.ac.kr/)で研究しています。

## マルチプレイヤーゲーム

<table>
<tr>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/ja/work/vector/"><img src="https://ysl-ryudo.github.io/assets/gameplay/vais-practice.webp" alt="CodeName VAIS gameplay" width="100%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/CodeNameVAIS">CodeName VAIS</a></strong><br>
<a href="https://ysl-ryudo.github.io/ja/work/vector/#reconnect-stages">6人対戦での再接続とキャラクターの状態復元</a><br>
<a href="https://github.com/YSL-RyuDo/ProjectVectorServerPublic">C++ サーバー</a> · <a href="https://github.com/YSL-RyuDo/projectVector">Unity クライアント</a> · <a href="https://www.youtube.com/watch?v=WqRBn-yWVdo">動画</a>
</td>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/ja/work/bnb/"><img src="https://ysl-ryudo.github.io/assets/gameplay/slapsquad-combat.webp" alt="Slap Squad gameplay" width="100%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/SlapSquad">Slap Squad</a></strong><br>
<a href="https://ysl-ryudo.github.io/ja/work/bnb/#confirmed-shop-ui">7種類の武器と購入結果を反映するショップ</a><br>
<a href="https://github.com/YSL-RyuDo/SlapSquadServer">C++ サーバー</a> · <a href="https://github.com/YSL-RyuDo/SlapSquad">Unity クライアント</a> · <a href="https://www.youtube.com/watch?v=1LMGsY_qY_8">動画</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/ja/work/magicwar/"><img src="https://ysl-ryudo.github.io/assets/gameplay/arcana-deck.webp" alt="Arcana Duel spell deck" width="33%"><img src="https://ysl-ryudo.github.io/assets/gameplay/arcana-combat.webp" alt="Arcana Duel combat" width="33%"><img src="https://ysl-ryudo.github.io/assets/evidence/arcana-deck-after.webp" alt="Arcana Duel deck edit" width="33%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/ArcanaDuel">Arcana Duel</a></strong><br>
<a href="https://ysl-ryudo.github.io/ja/work/magicwar/#db-worker">魔法デッキの編成とDB処理専用のワーカー</a><br>
<a href="https://github.com/YSL-RyuDo/ArcanaDuelServerPublic">C++ サーバー</a> · <a href="https://github.com/YSL-RyuDo/ArcanaDuelClient">Unity クライアント</a> · <a href="https://www.youtube.com/watch?v=MJo1y09kzd4">動画</a>
</td>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/ja/work/dumbguys/"><img src="https://ysl-ryudo.github.io/assets/gameplay/dumbguys-movement.webp" alt="DumbGuys gameplay" width="100%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/DumbGuys">DumbGuys</a></strong><br>
<a href="https://ysl-ryudo.github.io/ja/work/dumbguys/">2人が同じルームで試合を始めるまで</a><br>
<a href="https://github.com/YSL-RyuDo/DumbGuysServerPublic">C++ サーバー</a> · <a href="https://github.com/YSL-RyuDo/DumbGuys">Unity クライアント</a> · <a href="https://www.youtube.com/watch?v=Z4tffAvRjJs">動画</a>
</td>
</tr>
</table>

CodeName VAISでは6人対戦の途中で1人の接続を切り、復帰後にID、体力、位置、ほかの5人とラウンドの状態を確認しました。[再接続の実装](https://github.com/YSL-RyuDo/ProjectVectorServerPublic/blob/main/ProjectVectorServer/ProjectVectorServer/ReconnectService.inl) · [結合テスト](https://github.com/YSL-RyuDo/ProjectVectorServerPublic/blob/main/Tests/ReconnectIntegration.py)

その他のプロジェクト　[DeathGuider](https://ysl-ryudo.github.io/ja/work/deathguider/) · [Cylinder](https://ysl-ryudo.github.io/ja/work/cylinder/) · [RE:BOUND](https://ysl-ryudo.github.io/ja/work/rebound/) · [Moonlit Hotel](https://ysl-ryudo.github.io/ja/work/moonlit/) · [PitchLab](https://ysl-ryudo.github.io/ja/work/pitchlab/)

## 論文と発表

Slap Squadのショップを作るとき、アイテムの価格を固定するか、需要に応じて変えるかで迷いました。これがCISC-Wの論文の出発点です。仮想プレイヤー400人の30日間の購買を20回シミュレーションし、両者を比較しました。

| 学会 | 研究テーマ | 資料 |
| --- | --- | --- |
| [ICEA 2026](https://github.com/YSL-RyuDo/ICEA2026ModProvenanceResearch) | [ゲームMODを構成する複数の出典をたどる](https://ysl-ryudo.github.io/ja/research/mod/) | [PDF](https://github.com/YSL-RyuDo/ICEA2026ModProvenanceResearch/blob/main/paper/icea-2026-paper.pdf) · [スライド](https://github.com/YSL-RyuDo/ICEA2026ModProvenanceResearch/blob/main/presentation/icea-2026-en.pptx) |
| [KSAVS 2026](https://github.com/YSL-RyuDo/KSAVS2026SoftwareProvenanceSurvey) | [ソフトウェア部品の出典を特定する5手法の比較](https://ysl-ryudo.github.io/ja/research/ksavs/) | [PDF](https://github.com/YSL-RyuDo/KSAVS2026SoftwareProvenanceSurvey/blob/main/paper/ksavs-2026-paper.pdf) · [スライド](https://github.com/YSL-RyuDo/KSAVS2026SoftwareProvenanceSurvey/blob/main/presentation/ksavs-2026-ko.pptx) |
| [WISA 2026](https://github.com/YSL-RyuDo/WISA2026GameAssetVerification) | [C2PAと知覚ハッシュによるゲーム画像の検証](https://ysl-ryudo.github.io/ja/research/wisa/) | [PDF](https://github.com/YSL-RyuDo/WISA2026GameAssetVerification/blob/main/paper/WISA_2026_paper.pdf) · [ポスター](https://github.com/YSL-RyuDo/WISA2026GameAssetVerification/blob/main/paper/WISA_2026_poster.pdf) |
| [CISC-W 2025](https://github.com/YSL-RyuDo/CISCW2025GameEconomy) | [Slap Squadの価格設定と消費パターン](https://ysl-ryudo.github.io/ja/research/cisc/) | [PDF](https://github.com/YSL-RyuDo/CISCW2025GameEconomy/blob/main/paper/cisc-w-2025-paper.pdf) · [ポスター](https://github.com/YSL-RyuDo/CISCW2025GameEconomy/blob/main/paper/cisc-w-2025-poster.pdf) |
## 勉強会と講演

2025年はO2CUBEでC言語とコンピュータアーキテクチャの勉強会を担当しました。I2PとO2CUBEが共催した第1回I2P CONでは運営チームを率い、Slap Squadの価格実験について講演しました。

[データで設計するゲーム経済](https://www.youtube.com/watch?v=oq_e0TAwvJg) · [全8講演](https://www.youtube.com/playlist?list=PLasCP_DA1SqCpSkwDldbMDsLXMayEEKgu)

<details>
<summary>学歴 · 弘益大学校 世宗キャンパス</summary>

- 2026年9月 – 現在 · ゲーム学科（工学）修士課程
- 2025年3月 – 2026年8月 · ゲームソフトウェア専攻 学部研究生
- 2021年 – 2026年8月 · ゲームソフトウェア専攻 学士

</details>
