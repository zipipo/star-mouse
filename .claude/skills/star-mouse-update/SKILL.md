---
name: star-mouse-update
description: 유진이 동물실에서 한 작업(물 교체, Mating 종료(수컷 빼기), 출산, 분리, 사망·실험, 라벨 사진, 당번 엑셀)을 말하거나 사진·엑셀을 주고 STAR Mouse 사이트(zipipo.github.io/star-mouse)에 반영해달라고 할 때. 사이트 '현황 보내기' 내용을 받아 라벨·엑셀과 DOB로 맞춰보고, '작업 붙여넣기'용 JSON을 만들어 준다.
---

# STAR Mouse 작업 반영

사이트 데이터(Firestore)는 로그인해야 보이므로 클라우드 세션에서 직접 못 읽는다. 대신 사이트에 있는 두 버튼으로 주고받는다.

- **관리 탭 → `Claude 현황 보내기`**: 지금 cage·litter·최근 기록 120개를 JSON으로 복사 (두 버튼 모두 유진 관리자 계정에만 보임)
- **관리 탭 → `Claude 작업 붙여넣기`**: Claude가 만든 JSON을 붙여넣고 미리보기 → 저장 (당번·관리자). 한 줄이라도 ✗면 저장 안 됨. 저장된 기록에는 `via:"붙여넣기"`가 붙는다. note는 미리보기에만 보이고 기록에는 안 남는다 (기록 탭에서 다른 사람이 헷갈려서 뺌).
- 크롬이 연결된 세션(데스크톱 앱 + Claude in Chrome)이면 사이트 콘솔에서 `starAgent.snapshot()`, `starAgent.preview(ops)`, `await starAgent.apply(ops, note)`를 바로 쓴다. 저장 전에 preview 결과를 유진에게 보여주고 확인받는다.
- `apply` 결과의 `undo`가 되돌리기 id다. 잘못 넣었으면 `await starAgent.undo(id)`로 그 저장 직전 상태로 돌린다 (그 cage를 그 뒤 다른 저장이 바꿨으면 막힘 → op로 직접 고침). snapshot events의 기록 id를 넣어도 같은 저장 묶음을 찾아 되돌린다. delEvent·editEvent는 되돌리기 대상이 아님.

## 사이트 화면 (유진이 동물실에서 보는 것)

- **당번 메모 vs 인수인계**: 당번 메모(`dutyNotes`)는 할 일이 아니라 **그 기간 동안 올려두는 메모**(12/21, 예: 남은 NTBC 18 vial). `until`까지 오늘 할 일 탭 맨 위와 인수인계 탭에 보이고 지나면 저절로 사라짐. 기본은 이번 당번 끝나는 날. 했음 버튼 없음. 인수인계(`handovers`)는 당번 끝날 때 다음 당번에게 한 번 보내는 글이고, 쓸 때 그 당번 메모가 초안으로 들어감. snapshot `duty.now/next`가 지금·다음 당번, `handovers`(text 80자까지), `dutyNotes`(보이는 것만)가 들어 있음.
- 위 띠는 지금 당번이 받은(to에 이름이 든) 인수인계 중 미확인 최근 것만. 오늘 할 일의 '인수인계 확인'도 받는 사람에게만.
- 첫 화면 **오늘 할 일**: Mating 종료(Mating D14~, 버튼 [종료]) · 출산 확인(Mating 시작 + 19일~, 빨강 안 됨. [출산 n마리] / [다음에 (요일)] = 다음 동물실 가는 날까지 숨김, `snoozeTo` / [출산 없음] → [출산 대기 끝내기] 두 번 눌러야 대기 해제) · 새끼 다시 세기(출산 D14, 다시 센 날은 `pups.cnt`) · 암수분리(출산 + 35일) · (LMO 관리대장 작성은 12/21부터 할 일에서 뺌, 코드 `LMO_ON=false`) · NTBC 교체(마지막 전체 교체 + 7일) · NTBC 4마리↑(전체 교체 다음 동물실 가는 날) · 케이지 교체(출산 D14, 3주 지나면 빨강, 한 날은 `pups.chg`) · 인수인계 쓰기(당번 2주째 목요일, 그 당번 week로 쓴 인수인계 있으면 안 뜸) · 인수인계 미확인 · 출산 기록 없는 새끼. 빈 cage(마리 0, Mating·대기 없음)는 카드에서 숨고, 열린 창은 저장하자마자 닫힘. 지난 일은 빨강으로 위에. [다음에]는 `snoozeTo`에 다시 뜰 날짜(월→목, 화→금, 수→목, 목→월, 금→화, 토·일→월)로 남고 기록도 남는다.
- 케이지 카드 제목은 라벨지처럼 **`♀ 26.04.06 / ♂ 26.06.21`** (Mating 중이면 데려온 수컷 DOB), cage id는 작게 아래. 같은 DOB cage는 카드의 ♂·♀ 마리수로 구분한다. 유진이 라벨 DOB로 말하면 검색칸(26.04.06 · 0406 · 4/6)으로 같은 cage를 찾게 하면 된다.
- 모든 저장은 첫 기록에 `chg`(바뀐 cage·litter 전후)가 붙고, 기록 없이 상태만 바뀌면 `상태 변경` 기록이 자동으로 남는다 (입력자 by 포함). 되돌리면 (12/21부터) 상태만 되돌리고 원래 기록을 지운다. `되돌림` 기록은 안 남는다 (일반 cage 개체 되돌리기는 원래 실험·사망 기록에서 그 개체만 빼고, 그 개체뿐이면 기록째 지움). 12/21 전 기록에는 `되돌림` 줄이 남아 있을 수 있고, snapshot events 7번째 칸 `되돌림됨`이면 이미 되돌린 저장이니 다시 반영하지 않는다.

- **지난 cage** (케이지 탭 거르기): 마리 0이 된 cage, 남은 cage 없는 litter, 끝난 일반 cage를 모아 봄. 잘못 끝낸 cage는 그 창의 [다시 살리기]로 마리수를 넣어 되돌림 (기록 '다시 살림'). 일반 cage는 이제 삭제하지 않고 「지난 cage로 보내기」(`st.genPast`).

## 순서

1. 유진에게 **`현황 보내기` 내용 붙여넣기**를 먼저 요청한다 (cage id를 추측하지 않는다). 없으면 그것부터 받는다.
2. 라벨 사진·당번 엑셀·말로 한 작업을 snapshot과 맞춘다.
   - **실제 위치·출산 cage는 파란색 라벨지 기준** (파랑 = Mating·출산·실험 같은 특이사항 cage, 노랑 = FRG 일반, 분홍 = FAH 일반).
   - 라벨 `Cage No. M(7) − F(3)` = ♂ litter #7 × ♀ litter #3. 줄 그은 값은 이전 값, 옆에 쓴 값이 지금 값.
   - litter는 **DOB로** 판단한다: snapshot `litters`의 `[key, dob, mom, dad, 종료]`에서 같은 line·DOB를 찾는다. 같은 날 DOB가 둘이면 (예: FRG 12·13 둘 다 09-24) 엄마·마리수로 구분하고 애매하면 묻는다.
   - 당번 엑셀의 `#번호`는 사이트 litter 번호와 밀려 있을 수 있다 (예: 엑셀 #12 = 사이트 FRG 13). 번호 말고 DOB로 맞춘다.
3. 안 맞는 곳을 표로 짧게 보여주고, 판단이 필요한 것만 묻는다 (마리수, 어느 cage인지).
4. `작업 붙여넣기`용 JSON을 코드 블록 하나로 준다. 날짜는 실제 한 날 (`YYYY-MM-DD`), 미래 날짜는 안 됨.
5. 붙여넣고 미리보기에서 ✗가 나오면 그 줄을 받아서 고친다.

## JSON 형식

```json
{"note":"11/16 유진·재혁 물 교체, Mating 종료","ops":[
  {"op":"mateEnd","cage":"FRG 3-C","date":"2026-11-16"},
  {"op":"birth","cage":"FAH 2-B","date":"2026-11-11","n":5,"text":"D14에 재확인"}
]}
```

| op | 필드 | 하는 일 |
|---|---|---|
| `mateEnd` | cage, date | Mating 종료: 수컷을 원래 cage(mate.from)로 돌려보내고 출산 대기로. 화면·기록·엑셀·카톡에는 'Mating 종료'로 보이고, 저장 타입은 예전대로 '수컷 빼기' |
| `birth` | cage, date, n?, unk?, join?, text? | 새끼 n. 같은 날·같은 엄마 litter·같은 아빠 litter가 이미 있으면 그 번호로 묶음 (랩 라벨 10-A, 10-B, 10-C처럼). 따로 번호를 주려면 `"join":false`, 특정 litter로 묶으려면 `"join":"FAH 10"`. 작아서 못 셌으면 `"unk":true` |
| `mate` | cage(♀ cage), f, male(♂ cage), m, date, id? | Mating 합사. ♀ 일부만이면 새 cage로 나눔 (`id`를 주면 그 번호) |
| `mateUndo` | cage 또는 cages:[…], date, text? | 잘못 합사한 Mating 취소: ♂ · 나눈 ♀를 원래 cage로, 출산 대기 안 켬, 메이팅 기록은 횟수 · 이력 · 엑셀에서 빠짐. ♀가 온 cage도 취소할 쌍이면 `cages`에 같이 넣음 |
| `birthUndo` | cage, date, wait?, text? | 출산 취소: 새끼(c.pups) 지우고 그 litter 삭제(분리된 cage 있으면 종료), 출산 대기로 되돌림. 대기 기준일은 출산 때 저장한 `fromWait`, 예전 기록(fromWait 없음)이면 `wait`(Mating 시작일) 필수 |
| `noBirth` | cage, date | 출산 대기 해제 |
| `ntCard` | cage, date | 출산 cage 라벨에 '케이지 교체 금지' 카드 걸었음 (`pups.card`) |
| `cageChg` | cage, date | 출산 cage 케이지 교체함 (`pups.chg`, 기록 '케이지 교체') |
| `mateStart` | cage, start, wait?, text? | Mating 시작일(또는 출산 대기 기준일) 고침. Mating·대기·새끼 다 없는 cage에 `"wait":true`면 start 기준으로 출산 대기를 새로 켬 |
| `ntbc` | date, scope (`"전체"` 또는 `"4마리↑"`), by?, text? | NTBC 교체: ntbcLog에 {date, scope, by} 추가 + NTBC 기록. by 생략하면 그 날짜 당번 2명 (예: `"유진·재혁"`) |
| `census` | cage, m?, f?, pups?, text?, date? | 실제 센 마리수로 맞춤 (실사). pups를 넣으면 `pups.cnt`에 그 날짜가 남아 '새끼 다시 세기' 할 일이 사라짐 |
| `death` / `euth` / `exp` | cage, m?, f?, pups?, text, date | 빼기 (폐사(저장 타입 사망) / 안락사 / 실험) |
| `wean` | cage, date, rows:[{sx:"♂",n,id?},{sx:"♀",n,id?}] | 새끼 암수 분리 → 새 cage. sx 필수. `id`에 라벨 번호(예: "FAH 10-C")를 넣으면 그대로, 없으면 litter-A, B…. `id`가 이미 있는 같은 litter·같은 성별 형제 cage면 거기로 합사 (Mating·출산 cage 안 됨) |
| `relabel` | cage, to, litter?, text? | cage 번호 바꾸기 (사이트 번호가 라벨과 다를 때). 다른 cage Mating 출처·당번 메모도 같이 바뀜, 지난 기록은 옛 번호로 남음 |
| `move` | cage, m?, f?, to ("new" 또는 cage id) | 이동 · 새 cage |
| `sex` | cage, mf? (♂→♀ 수), fm? (♀→♂ 수) | 성별 수정 |
| `memo` | cage, text | 메모 추가 |
| `memoDel` | cage, match, why? | 그 cage 메모 중 match 글자가 들어간 걸 모두 지움 (예전 메모 포함), `메모 지움` 기록. 맞는 메모가 없으면 ✗ → match를 snapshot cages의 notes 글자 그대로 짧게 |
| `litter` | litter, dob?, mom?, dad?, ended? | litter 정보 고침 (예: 엄마 litter 잘못) |
| `delEvent` | id, why | 잘못된 기록 삭제 (id는 snapshot events 첫 칸). '케이지 교체' 기록이면 cage의 교체함 표시(`pups.chg`)도 같이 지워져 할 일에 다시 뜸 |
| `purge` | ids:[기록 id…] | 관리자만, 붙여넣기로만 (기록 탭엔 버튼 없음). 유진이 고른 것만. 고른 기록을 지우고 `기록 정리 · N건` 한 줄만 남김 (지운 기록은 백업 `날짜-정리-시각`에). 되돌림 기록과 그 원래 기록은 같이 넣기 |
| `editEvent` | id, date?/cage?/type?/text?, why | 기록 고침 |
| `weight` | cage (일반 cage no), date, w | 일반 cage 체중. `w`는 개체별 객체 `{"♂①":26.4,"♂②":28.5}` 또는 cage 안 순서대로 적은 배열 `[26.4,28.5,24.2]`. 객체 키는 `♂①` 꼴, `m1` 꼴, 번호 하나, 개체 표시 글자 일부 다 됨. 같은 날짜 줄이 이미 있으면 거기에 덮어씀 |
| `genOut` | cage (일반 cage no), date, type (`"실험"`·`"사망"`·`"안락사"`), who?, text? | 일반 cage 개체 빼기. `who`는 `["♂①","♂②"]` 또는 개체 표시 글자 일부, 비우면 cage 전체. 마리수가 0이 되면 목록에서 내려감. 실험하면 체중과 같이 바로 넣을 것 |
| `log` | cage, type, text, date | 상태는 그대로, 기록만 남김 |
| `dutyNote` | text, until?, cage? | 당번 메모 올리기. until(YYYY-MM-DD)까지 보임, 없으면 이번 당번 끝나는 날. 할 일로는 안 뜸. cage는 snapshot에 있는 id만 |
| `dutyNoteDel` | match | 기간 전에 메모 내리기. match 글자가 들어간 것 하나. 둘 이상 맞으면 ✗ → match를 길게 (예전 이름 `dutyNoteDone`도 됨) |
| `handoverEdit` | id, from?, to?, week?, text?, why? | 인수인계 한 건 고침 (id는 snapshot handovers). from·to는 `"유진 · 재혁"` 꼴, week는 보내는 당번 기간 시작일 |
| `handoverToNote` | id | 인수인계를 당번 메모로 옮김 (원래 인수인계는 지우고 `인수인계 → 당번 메모` 기록) |

한 cage는 어른(분리한 새끼 포함) 최대 5마리. `wean` · `move`가 5마리를 넘기면 ✗ → rows를 나눠 쓴다 (`census`는 센 수 그대로라 안 막음). date는 꼭 `YYYY-MM-DD`.
NTBC · 체중 기록은 `delEvent`로 지우거나 `editEvent`로 date를 고치면 교체일 계산 · 체중 표도 같이 바뀐다 (12/21부터).

ops는 위에서부터 차례로 적용된다. 출산을 잘못 넣었으면 `birthUndo` 한 줄로 되돌린다 (원래 `출산` 기록은 남고 `출산 취소` 기록이 추가됨, 원래 기록까지 지우려면 `delEvent`). 출산을 다른 cage로 옮길 때는 `delEvent`(잘못된 출산 기록) + 잘못 붙은 새끼 정리(`census` pups 0 또는 `litter` ended) + 맞는 cage에 `birth` 순서로 쓴다. `delEvent`는 (NTBC · 체중 · 케이지 교체 말고는) 기록만 지우고 cage 상태는 안 바꾸니까 상태는 따로 op로 고친다.

## 규칙

- 출산 후 D14까지 cage 교체 금지라 새끼 수는 대략이다 → `text`에 "재확인 필요"를 넣고 D14 날짜를 알려준다.
- Mating 수컷은 2주(14일) 후 빼기, 출산 예정은 Mating 시작 + 19~21일.
- 모르는 건 지어내지 말고 묻는다. 확인 안 된 마리수는 넣지 않는다.
- 끝나면 `인수인계 엑셀`로 다음 번호를 받으라고 알려준다.
