# docs 에이전트 작업 규칙

## 작업 전 필수 확인

- 최신 사용자 지시와 이번 작업의 범위·승인을 확인한다.
- 총괄은 준비를 확인하고 지정 담당자에게 넘긴다. 인수한 담당자가 빌드·GUI·검증의 첫 실행을 맡는다.
- 공유 파일은 한 명만 수정한다. 공유 앱·프로필·기기·빌드 자원은 기존 담당의 인계와 잠금을 따른다.
- 유효한 검증 결과를 재사용하고, 이번 변경과 실제 위험에 필요한 검사만 한다.
- 결과와 다음 담당을 기존 이슈에 남긴다. 작업이 끝나면 자원을 반환하고 재생성 가능한 임시 산출물을 정리한다.

## 담당 범위

작가, 큐레이터, 기관, 개발자와 self-host 운영자의 공개 가능한 사용법 및 기여 안내를 담당한다.

spec/platform/manager/deployment의 공개 계약과 검증된 사용법을 설명한다.

## 시작과 작업

1. 이 파일, README, 현재 task의 명세와 선행 작업 evidence를 읽는다. 운영 접근권한이 있으면 operations의 구현 roadmap 및 contracts/security/quality 기준도 확인한다.
2. `git status --short`, remote와 현재 브랜치를 확인한다. 다른 작업자의 변경을 보존하고 `codex/<작업명>`에서 작업한다.
3. 현재 배정된 작업에 따라 제품 사용법을 보완하고 [README](README.md#구현-순서)의 공통 문서·community template 검증을 유지한다. T11-04는 과거 작업·증거 참조다.
4. 계약 변경은 version·호환성·consumer 영향과 migration 방법을 기록한다. operations/state.json의 상태 변경은 총괄 담당자와 조정한다.

## 공개·보안 경계

이 저장소는 GitHub에서 공개되어 있다. operations 및 Capture 저장소는 빌드·설치·CI 의존성이 될 수 없다. private submodule, private package와 secret을 필수 조건으로 추가하지 않는다. README·LICENSE·license-map.json의 문서 CC-BY-4.0 / 실행 코드 Apache-2.0 범위를 따른다. 공개 전환과 향후 라이선스 변경은 별도 기록과 검토 후 수행한다.

인증은 OS credential store 또는 환경별 secret store로 관리한다. 토큰, signing key, 원본 작품·사진·개인정보는 Git이나 로그에 기록하지 않는다. fixture는 synthetic 또는 재배포 권리를 확인한 자료를 사용한다. 실제 데이터 삭제·운영 변경은 복구를 검증한 가역적 방식만 사용한다. 신규 유료 서비스는 비용 확인과 전체 월 10,000원 예산 통제가 필요하며, 이 준비 단계에서는 사용하지 않는다.

## 검증과 완료

이 문서 저장소에는 제품 runtime, CI와 자동 test suite가 없다. 제품의 실제 실행과 검사 기준은 해당 공개 저장소 README이다. 없는 문서 build/test가 통과했다고 보고하지 않는다. 문서 검사: 링크·예제 명령, 새 환경 quickstart, 접근성 보기, 기여 안내와 비공개 자료 노출 여부를 검사한다.

문서 변경은 `git diff --check`, 링크/예제와 tracked tree를 확인한다. 코드가 추가되면 정상·실패·권한·재시도 경로를 task acceptance에 맞춰 검증하고 환경·명령·결과·제한을 남긴다. 기기·서명 검증은 실물 증거 없이 완료 처리하지 않는다.

PR에는 문제, 변경, 검증, 남은 조건을 적고 검토 후 merge한다. reset --hard, clean, force push를 기본 복구로 쓰지 않는다. 보안 보고 경로는 README를 따른다.
