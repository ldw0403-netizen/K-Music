# K-Music

Mornye 앱용 한국 음악 스트리밍 메타데이터 익스텐션 모음입니다. 벅스뮤직 · 멜론 · 지니뮤직 세 플랫폼을 지원합니다.

## 익스텐션 목록

| 익스텐션 | 버전 | 설명 |
| --- | --- | --- |
| Bugs Music | 2.4.0 | 벅스뮤직 메타데이터 프로바이더 |
| Melon Music | 2.4.0 | 멜론 메타데이터 프로바이더 |
| Genie Music | 2.4.0 | 지니뮤직 메타데이터 프로바이더 |

## 설치 방법

Mornye 앱에서 아래 URL을 익스텐션 레지스트리로 등록하세요.

```
https://raw.githubusercontent.com/ldw0403-netizen/K-Music/main/registry.json
```

## 주요 기능

**멀티소스 ISRC 매칭** Deezer → Spotify → MusicBrainz → iTunes → YouTube Music 순서로 트랙 ID를 조회합니다. 일치 항목이 발견되면 앱 다운로드 리졸버로 `deezer_id` / `spotify_id` / `apple_music_id`를 넘겨 이름 검색 없이 바로 다운로드합니다.

**한글 로마자 변환 폴백** ISRC 매칭이 모두 실패하면 한글 제목을 로마자로 변환해 Tidal / Qobuz 등 해외 소스를 검색합니다. 제목 별칭 테이블(이 별로부터 ↔ Unknown Planet 등)이 있는 곡은 기계 로마자 대신 공식 국제 등록명을 사용합니다.

**아티스트 · 트랙 별칭 테이블**

- 아티스트 별칭 260쌍 이상 (한글 ↔ 영문/로마자 활동명)
- 트랙 별칭 등록 (한글 제목 ↔ 국제 등록 영문 제목)

**레이트 리밋 대응** Deezer (40건/5초), iTunes (18건/60초) 페이싱 및 90초 백그라운드 재큐 처리로 대량 배치 매칭 안정성을 확보합니다.

**핸드오프 네임 클린업** 아티스트명의 라틴 괄호 접미사 제거(`소연 (SOYEON)` → `소연`), 제목의 조사 앞 띄어쓰기 정리 등 다운로드 소스 이름 검색 성공률을 높입니다.

## 버전 히스토리

**2.4.0** (2026-11-28) 곡 단위 Apple Music URL 전달 — `external_links.appleMusic`가 기존에 `?i=` 쿼리를 떼어 앨범 단위 URL만 넘겨서, song.link 기반 다운로드 리졸버(아마존 뮤직 등)가 곡 ASIN(`trackAsin`) 대신 앨범 ASIN만 받아 한글 곡 다운로드가 실패하던 문제를 고친다. iTunes `trackViewUrl`의 `?i=트랙ID`를 유지하고, 쿼리가 없으면 `apple_music_id`로 곡 단위 URL을 재구성한다(부가 쿼리 `&uo=4` 등은 정리). 실측(2026-11-28, 벅스 TOP100 일간차트): 퇴사할게여 → 아마존 `B0HGBMZ8XZ`, 그대만 있다면 → `B0CFSWH6XZ`, 외사랑 → `B0GZH8YWSX` 확보 확인. 아마존 확장 2.3.20은 `apple_music_id`를 직접 읽지 않으므로, 앱이 `checkAvailability`에 appleMusic 소스 URL을 넘길 때 이 곡 단위 URL이 답이 된다.

**2.3.3** (2026-11-17) `DELIVER_APPLE_MUSIC_ID` 활성화 — iTunes에서 찾은 트랙의 `apple_music_id`를 앱 리졸버로 전달합니다. Deezer/Spotify에서 잡히지 않던 곡도 애플뮤직 경로로 다운로드됩니다.

**2.3.2** (2026-11-16) 트랙 별칭 3건 추가: 나는 반딧불 ↔ I Am a Firefly (황가람), 퇴사할게여 ↔ I'm gonna TOESA (소연), 그대만 있다면 ↔ If I Have You Only (너드커넥션)

**2.3.1** (2026-11-15) 로마자 폴백 시 별칭 테이블 등록 곡은 공식 영문명 우선 사용

**2.3.0** (2026-11-10) 핸드오프 네임 클린업 추가

**2.2.9** (2026-11-09) iTunes KR 스토어프런트 폴백 추가, 뮤직비디오 필터링

**2.2.8** (2026-11-08) 번역 제목 별칭 쿼리 우선순위 개선, 영원은 그럴듯 ↔ Forever Has Always Been (Redoor) 등록

## 라이선스

MIT

---

*개발: [ldw0403-netizen](https://github.com/ldw0403-netizen)*
