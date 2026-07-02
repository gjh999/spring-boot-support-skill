## 변경 내용
<!-- 무엇을 왜 바꿨는지 -->

## 유형
- [ ] 스킬 개선 (기존 스킬 수정)
- [ ] 새 스킬 추가
- [ ] references/ 심화 가이드 보강
- [ ] 문서(README·AGENTS·CLAUDE) 개선
- [ ] 버그/낡은 API 수정

## 체크리스트 (필수 규약)
- [ ] **3개 도구 폴더 동기화** — `claude/`·`codex/`·`cursor/` 의 해당 스킬을 함께 갱신함
- [ ] **일반 Spring Boot·최신 API 유지** — 프로젝트명/포트/프레임워크 구조 하드코딩 없음, 구식 API(WebSecurityConfigurerAdapter·antMatchers·javax.*) 미사용
- [ ] **민감정보 없음** — 토큰·키·비밀번호·개인정보 미포함
- [ ] **문서 동기화** — 스킬 추가/삭제 시 README·AGENTS·CLAUDE 표·설치 안내 갱신
- [ ] 코드 스니펫이 Spring Boot 3.x / Java 17 기준으로 정확함

## 확인 방법
<!-- 어떻게 검증했는지 (예: 스니펫을 실제 프로젝트에 적용해 컴파일·동작 확인) -->
