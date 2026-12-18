[![Young-Sang Lee — C++ Game Servers / Unity](https://raw.githubusercontent.com/YSL-RyuDo/YSL-RyuDo/main/assets/multiplayer.svg)](https://ysl-ryudo.github.io/ko/)

[English](https://github.com/YSL-RyuDo/YSL-RyuDo/blob/main/README.md) · **한국어** · [日本語](https://github.com/YSL-RyuDo/YSL-RyuDo/blob/main/README.ja.md)　 • 　[포트폴리오](https://ysl-ryudo.github.io/ko/) · [이력서](https://ysl-ryudo.github.io/ko/resume/) · [YouTube](https://www.youtube.com/@%EC%9D%B4%EC%98%81%EC%83%81-e1q)

멀티플레이 게임의 C++ 서버와 Unity 클라이언트를 개발하는 이영상입니다. 홍익대학교 게임학과 석사과정에서 [GCT Lab](https://www.gctlab-hongik.ac.kr/) 연구에 참여하고 있습니다.

## 멀티플레이 게임

<table>
<tr>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/ko/work/vector/"><img src="https://ysl-ryudo.github.io/assets/gameplay/vais-practice.webp" alt="CodeName VAIS gameplay" width="100%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/CodeNameVAIS">CodeName VAIS</a></strong><br>
<a href="https://ysl-ryudo.github.io/ko/work/vector/#reconnect-stages">6인 경기 도중 끊긴 연결과 캐릭터 상태 복원</a><br>
<a href="https://github.com/YSL-RyuDo/ProjectVectorServerPublic">C++ 서버</a> · <a href="https://github.com/YSL-RyuDo/projectVector">Unity 클라이언트</a> · <a href="https://www.youtube.com/watch?v=WqRBn-yWVdo">영상</a>
</td>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/ko/work/bnb/"><img src="https://ysl-ryudo.github.io/assets/gameplay/slapsquad-combat.webp" alt="Slap Squad gameplay" width="100%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/SlapSquad">Slap Squad</a></strong><br>
<a href="https://ysl-ryudo.github.io/ko/work/bnb/#confirmed-shop-ui">무기 7종과 서버 응답에 맞춰 갱신되는 상점</a><br>
<a href="https://github.com/YSL-RyuDo/SlapSquadServer">C++ 서버</a> · <a href="https://github.com/YSL-RyuDo/SlapSquad">Unity 클라이언트</a> · <a href="https://www.youtube.com/watch?v=1LMGsY_qY_8">영상</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/ko/work/magicwar/"><img src="https://ysl-ryudo.github.io/assets/gameplay/arcana-deck.webp" alt="Arcana Duel spell deck" width="33%"><img src="https://ysl-ryudo.github.io/assets/gameplay/arcana-combat.webp" alt="Arcana Duel combat" width="33%"><img src="https://ysl-ryudo.github.io/assets/evidence/arcana-deck-after.webp" alt="Arcana Duel deck edit" width="33%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/ArcanaDuel">Arcana Duel</a></strong><br>
<a href="https://ysl-ryudo.github.io/ko/work/magicwar/#db-worker">마법 덱 구성과 DB 요청 전용 스레드</a><br>
<a href="https://github.com/YSL-RyuDo/ArcanaDuelServerPublic">C++ 서버</a> · <a href="https://github.com/YSL-RyuDo/ArcanaDuelClient">Unity 클라이언트</a> · <a href="https://www.youtube.com/watch?v=MJo1y09kzd4">영상</a>
</td>
<td width="50%" valign="top">
<a href="https://ysl-ryudo.github.io/ko/work/dumbguys/"><img src="https://ysl-ryudo.github.io/assets/gameplay/dumbguys-movement.webp" alt="DumbGuys gameplay" width="100%"></a>
<br><strong><a href="https://github.com/YSL-RyuDo/DumbGuys">DumbGuys</a></strong><br>
<a href="https://ysl-ryudo.github.io/ko/work/dumbguys/">두 플레이어가 같은 방에서 경기를 시작하기까지</a><br>
<a href="https://github.com/YSL-RyuDo/DumbGuysServerPublic">C++ 서버</a> · <a href="https://github.com/YSL-RyuDo/DumbGuys">Unity 클라이언트</a> · <a href="https://www.youtube.com/watch?v=Z4tffAvRjJs">영상</a>
</td>
</tr>
</table>

코드네임 바이스에서 여섯 명이 경기하는 도중 한 명의 연결을 끊어 봤습니다. 다시 접속했을 때 같은 캐릭터가 같은 위치와 체력으로 돌아오는지, 나머지 다섯 명과 라운드 상태까지 맞는지 확인했습니다. [재접속 코드](https://github.com/YSL-RyuDo/ProjectVectorServerPublic/blob/main/ProjectVectorServer/ProjectVectorServer/ReconnectService.inl) · [통합 테스트](https://github.com/YSL-RyuDo/ProjectVectorServerPublic/blob/main/Tests/ReconnectIntegration.py)

다른 프로젝트　[DeathGuider](https://ysl-ryudo.github.io/ko/work/deathguider/) · [Cylinder](https://ysl-ryudo.github.io/ko/work/cylinder/) · [RE:BOUND](https://ysl-ryudo.github.io/ko/work/rebound/) · [Moonlit Hotel](https://ysl-ryudo.github.io/ko/work/moonlit/) · [PitchLab](https://ysl-ryudo.github.io/ko/work/pitchlab/)

## 논문과 발표

슬랩스쿼드 상점을 만들면서 아이템 가격을 고정할지, 수요에 따라 바꿀지 고민했습니다. 이 질문이 CISC-W 논문으로 이어졌습니다. 가상 플레이어 400명의 30일간 구매를 20회 시뮬레이션해 두 정책을 비교했습니다.

| 학회 | 연구 주제 | 자료 |
| --- | --- | --- |
| [ICEA 2026](https://github.com/YSL-RyuDo/ICEA2026ModProvenanceResearch) | [여러 게임 MOD에서 가져온 구성요소의 출처 복원](https://ysl-ryudo.github.io/ko/research/mod/) | [PDF](https://github.com/YSL-RyuDo/ICEA2026ModProvenanceResearch/blob/main/paper/icea-2026-paper.pdf) · [발표](https://github.com/YSL-RyuDo/ICEA2026ModProvenanceResearch/blob/main/presentation/icea-2026-en.pptx) |
| [KSAVS 2026](https://github.com/YSL-RyuDo/KSAVS2026SoftwareProvenanceSurvey) | [소프트웨어 구성요소 출처 식별 기법 5종 비교](https://ysl-ryudo.github.io/ko/research/ksavs/) | [PDF](https://github.com/YSL-RyuDo/KSAVS2026SoftwareProvenanceSurvey/blob/main/paper/ksavs-2026-paper.pdf) · [발표](https://github.com/YSL-RyuDo/KSAVS2026SoftwareProvenanceSurvey/blob/main/presentation/ksavs-2026-ko.pptx) |
| [WISA 2026](https://github.com/YSL-RyuDo/WISA2026GameAssetVerification) | [C2PA와 지각 해시를 이용한 게임 이미지 에셋 검증](https://ysl-ryudo.github.io/ko/research/wisa/) | [PDF](https://github.com/YSL-RyuDo/WISA2026GameAssetVerification/blob/main/paper/WISA_2026_paper.pdf) · [포스터](https://github.com/YSL-RyuDo/WISA2026GameAssetVerification/blob/main/paper/WISA_2026_poster.pdf) |
| [CISC-W 2025](https://github.com/YSL-RyuDo/CISCW2025GameEconomy) | [슬랩스쿼드의 가격 정책에 따른 소비 패턴 분석](https://ysl-ryudo.github.io/ko/research/cisc/) | [PDF](https://github.com/YSL-RyuDo/CISCW2025GameEconomy/blob/main/paper/cisc-w-2025-paper.pdf) · [포스터](https://github.com/YSL-RyuDo/CISCW2025GameEconomy/blob/main/paper/cisc-w-2025-poster.pdf) |
## 강의와 발표

2025년 오투큐브 소프트팀장으로 C 언어와 컴퓨터구조 스터디를 진행했습니다. I2P와 오투큐브가 함께 연 첫 I2P CON에서는 운영팀장을 맡고 슬랩스쿼드의 가격 실험을 발표했습니다.

[데이터로 설계하는 게임 경제](https://www.youtube.com/watch?v=oq_e0TAwvJg) · [발표 영상 8편](https://www.youtube.com/playlist?list=PLasCP_DA1SqCpSkwDldbMDsLXMayEEKgu)

<details>
<summary>학력 · 홍익대학교 세종캠퍼스</summary>

- 2026.09 – 현재 · 게임학과(공학) 석사과정
- 2025.03 – 2026.08 · 게임소프트웨어전공 학부연구생
- 2021 – 2026.08 · 게임소프트웨어전공 학사

</details>
