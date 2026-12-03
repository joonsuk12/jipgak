# 진행 상황

> 세션을 시작하면 이 파일부터 읽고, 끝날 때 갱신합니다.

## 현재 단계: v0 완료 (2026-11-18). 다음은 v1 (검토 항목 확정 → 화면)

## 완료
- [x] 기획·아키텍처·결정 문서 작성 (2026-11-17)
- [x] v1 대상 2개 상품 공식 출처 요약 (`docs/sources/`, 2026-11-17 확인)
- [x] 골든 케이스 초안 (`docs/golden-cases.md`) — 사용자 검토 필요
- [x] 판정 테스트 화면 (2026-11-18): `apps/mobile-web/src/screens/playground/`. 골든 케이스 프리셋을 불러와 입력을 바꾸면 즉시 다시 판정. 프리셋 = 골든 기대값 테스트 포함. `pnpm --filter @jipgak/mobile-web dev`로 실행
- [x] 사용자 검토 항목 정리: `docs/REVIEW.md`
- [x] 계약 체결·전세 담보별 한도를 "가능 + 안내"로 변경 (D-15, 2026-11-18). 골든 P13·J11 추가
- [x] 집 크기를 평형 중심으로 표시 (D-25, 2026-11-24): 25·30·34평형 버튼이 먼저, 전용면적 직접 입력은 보조. 평형 기준값은 `screens/wizard/areaTypes.ts` 한 곳
- [x] 면적 입력 도움 (D-23, 2026-11-24): 흔한 크기 59·74·84㎡ 버튼, 전용 평 → ㎡ 변환기, 입력한 ㎡의 평 환산 표시. `screens/wizard/AreaField.tsx`, 변환 함수 `format.ts`(`pyeongToM2`)
- [x] v1 코드 리뷰 반영 (2026-11-24): 8건 수정 — 면적 소수점(84.97) 입력, 불가 결과엔 안내 문구 없음(엔진), 결과 판정 오류 시 화면 유지, 미래 혼인신고일 경고, 이어 하기 안내를 복원된 단계에 표시·단계 범위 보정, 계산서 합계와 순자산 칸 불일치 안내, hasAnyAnswer 키 순서 무관, 용어집 파서 정리. 테스트 113개
- [x] 테스트 전체 재점검 (2026-11-23): 72개 기대값을 원문 기준으로 다시 계산 → 71개 일치, J12 1건 오류(지역 모르면 보증금 3억도 "확인 필요"로 봄) → 전세 보증금 조건 재표현, J12 수정·J13 추가. 한눈에 보기 문서 `docs/TEST-CASES.md`
- [x] 검토 B 항목 확정 (D-19, 2026-11-23): 기금 구입·중도금 대출 이력 입력 추가(골든 P14), 규제지역 모름 안내 추가(골든 P15)
- [x] 순자산 계산 도우미 넣기로 결정 (D-18, 2026-11-18). 사양은 아래 "다음 할 일" 6번
- [x] 원문 재검증 (2026-11-18, D-17): 두 상품 수치 모두 일치. 소득·순자산·다자녀 산정 기준을 `docs/sources/income-and-assets.md`로 추가, 골든 케이스에 원문 근거 표 추가
- [x] 용어집 `docs/GLOSSARY.md` (2026-11-18): 용어별 💬 한 줄 안내 + 상세 설명 + 개발자 메모. ★ = 화면에 항상 표시. 정책 수치는 sources 참조
- [x] v0 (2026-11-17~18): 모노레포, 엔진(`types`·`dates`·`facts`·`conditions`·`evaluate`·`limit`), 규칙 스키마와 상품 규칙 2개, 골든 테스트(P·J·R 전부 통과, 모순으로 보류한 케이스 없음), mobile-web 뼈대와 데이터 어댑터, `public-config/config.json`, CI

## 출시 전 작업 순서 (D-26, 2026-11-25 확정, 위에서부터)
1. [x] **검증 (2026-11-26):** 결과는 `docs/sources/official-calculator-check.md`. 전세(J01·J02·J04, 금리표 16칸)와 자격 기준은 일치. **구입자금 한도 불일치(P01·P02·P09):** 공식은 지역별 소액임차보증금(서울 5,500만 등)을 빼는데 집각은 0으로 가정. 수정 방식은 사용자 결정 대기
2. [x] **규칙 보강 (2026-11-26):** 소액임차보증금 공제(D-27), 기한이익상실 이력 안내(두 상품 manualChecks), 접수일 기준 날짜 안내 `Result.timing`·DTI 간이 계산 `Result.dti`(D-28, 골든 P19·P20 및 DTI 3건). 화면 표시는 3단계
3. [x] **화면 (2026-11-26):** 결과 카드에 접수일 날짜 안내(제목 아래, expires=amber·opens=pine)와 DTI 경고(한도 밑, 요약 줄에도 표시), 결과 맨 위에 "1차 판정" 문구와 기준 오래됨 경고(확인일 + 4개월), 맨 아래 "신청하려면"(계약 → 기한 → 기금e든든·수탁은행 → 제출서류 링크, 공식 마법사 링크, 상담 1566-9009, 특수 대상 안내). 위저드: 자녀 질문 제거(엔진 기능 유지), 구입자금 청약통장 구간 질문, 소득 "자세히"에 사회초년생 기준. 코드 `components/ResultCard.tsx`, `screens/wizard/ResultGuide.tsx`
4. [x] **출시 필수 (2026-11-26):** 글꼴을 Fontsource npm 패키지로 앱에 포함하고 Google Fonts 링크 삭제(브라우저 요청이 localhost 한 곳뿐임을 확인). 개인정보 처리방침 `/#/privacy`(`screens/PrivacyPolicy.tsx`: 수집 없음, 기기 저장 키와 지우는 법, 호스팅 접속 기록, 외부 링크, 제3자 제공 없음, 시행일 2026-11-26). 면책 문구: 첫 화면(참고용 1차 판정 + 처리방침 링크), 결과 맨 아래(오류 가능·손해 불책임·원문 확인 + 처리방침 링크). 문의처는 사용자가 정할 때까지 처리방침에서 숨김(D-29)
5. [x] **점검 (2026-11-26):** 9009269 이후 변경분 코드 리뷰(코드 규칙·요구사항 두 갈래)와 보안 점검. 고친 것: 자녀 질문을 없앤 뒤에도 예전에 저장한 자녀 수가 금리 우대에 들어가던 버그(복원·엔진 전달 제거), 같은 정의를 여러 곳에서 참조하면 날짜 안내가 겹치던 문제, DTI 경고에 "기존 대출이 있으면 은행이 다시 계산" 추가, 전세 결과 금리 설명에서 "청약저축" 제거, "신청하려면" 1단계를 구입·전세·둘 다에 맞게, 상담 전화 이름 "주택도시기금 콜센터", 청약 힌트 오타, sources/newlywed-purchase.md DTI 설명 갱신. 보안: 화면의 외부 요청은 `/config.json` 읽기뿐(입력값 없음), 비밀값·개인 연락처 없음, Cloudflare Pages 보안 헤더 `public-config/_headers` 추가(CSP로 같은 출처만 허용, D-30. 빌드 결과에 헤더를 붙여 띄워서 화면·글꼴 정상 확인). 테스트 136개
   - 보류(판단 지적, 출시 후 정리): 신청 기한 문구가 규칙 `manualChecks`와 `ResultGuide.tsx`에 중복, 상품별 화면 안내를 rule id로 찾음(상품이 늘면 규칙 데이터로 옮김), `Lookup.whenUnknown`을 엔진이 읽지 않음(값이 'max' 하나뿐), Playground가 `wizard/zones`를 가져다 씀, `region(home, withRegulated)` 인자 이름
6. [ ] **배포:** GitHub 비공개 레포 생성·push 완료(2026-11-26, https://github.com/joonsuk12/jipgak, 첫 CI 통과). Node 버전 `.node-version`(22). **남은 것: Cloudflare Pages 연결(사용자가 직접)**
   - Cloudflare 대시보드 → Workers & Pages → 만들기 → Pages → Git에 연결 → `joonsuk12/jipgak` 선택(GitHub 권한 허용은 사용자가)
   - 프레임워크 사전 설정: 없음 / 빌드 명령: `pnpm build` / 빌드 출력 디렉터리: `apps/mobile-web/dist` / 루트 디렉터리: 비움
   - 배포 후 확인: `*.pages.dev` 주소에서 응답 헤더에 CSP가 붙는지(`_headers`), 첫 화면·결과·`/#/privacy`, 브라우저 요청이 같은 출처뿐인지
   - 빌드가 pnpm 버전 문제로 실패하면 빌드 명령을 `npx pnpm@12.21.0 install --frozen-lockfile && npx pnpm@12.21.0 build`로 바꿈

## 다음 할 일 (v1, 위에서부터 순서대로)
1. [x] 사용자 검토 반영: A 항목(D-15), B 항목(D-19) 완료. 남은 C 항목은 화면 작업하며 처리
2. [x] GitHub 원격 레포 push 후 CI 첫 실행 확인 (2026-11-26 통과)
3. [ ] `rules-data/build.ts`: 규칙 번들 `rules-<version>.json` + `manifest.json`(버전, 해시) 생성, `StaticRulesSource`에 manifest 확인·로컬 캐시 추가
4. [x] 화면: 목적 선택 → 입력 위저드("모름" 허용) → 결과 목록 → 상세(조건별 체크리스트, 근거 링크, 예상 한도·금리 범위)
   - [x] 입력 위저드 (2026-11-23): `src/screens/wizard/`. 목적 → 혼인·자녀 → 소득 → 순자산 → 이력 → 살 집/전세 집 → 결과. 답 모델 `answers.ts`(+`test/wizard.test.ts`), 결과는 `components/ResultCard.tsx`(테스트 화면과 공유)
   - [x] 결과 화면 (2026-11-23, D-21): 상품별 요약(도장) → 상세(맞지 않음 → 모름+"답하러 가기" → 충족 접힘), "결과 다시 보기", 금리 범위 설명, 지난 결혼 예정일 경고, 신청 기한 안내. 지역 모르면 예상 한도 없음(골든 P16·J12)
   - [ ] 청약저축(금리 우대)은 위저드에서 아직 묻지 않음
5. [x] 화면 용어 도움말 (D-16, 2026-11-23): `docs/GLOSSARY.md`를 빌드 때 `?raw`로 읽어 `src/glossary.ts`가 파싱. 질문·결과에 한 줄 안내 + "자세히"(`components/Help.tsx`). 화면에서 쓰는 용어 목록은 `TERM`, 빠진 용어·개발자 메모 노출은 `test/glossary.test.ts`가 잡음
6. [x] 순자산 계산 도우미 (D-18, 2026-11-24): 순자산 단계의 "모르겠으면 항목별로 계산하기" → 더하는 것 9개·빼는 것 3개 계산서 → "이 금액으로 넣기". 항목·안내는 `screens/wizard/assetItems.ts`(기준 `docs/sources/income-and-assets.md` 2절), 합산 `sumAssetItems`(+`test/assetItems.test.ts`). 하나라도 모름이면 합계 모름, 빚이 더 많으면 0. 엔진에는 합계만 넘김
7. [x] 입력값 기기 저장 (D-22, 2026-11-24): `src/platform/storage.ts`(웹 localStorage, 막히면 메모리), `screens/wizard/answersStore.ts`(버전 키, 값 검사 후 복원), 위저드 자동 저장·이어 하기·"입력 지우기". 테스트 `test/storage.test.ts`
8. [x] 가구원 수별 평균 주거면적 안내 (D-24, 2026-11-24): 면적 칸의 "다른 집은 보통 얼마나 넓게 살까요?" 표(1인 44.0㎡ ~ 5인 이상 87.1㎡). 출처는 국토부 2019년 주거실태조사를 주택산업연구원이 재분석한 값(`docs/sources/household-area.md`). 국토부 최신 가구원 수별 표를 찾으면 교체
9. [ ] 출시 전: 글꼴(Gowun Batang, IBM Plex Sans KR)을 Google Fonts 대신 자체 호스팅으로 바꿀지 검토(외부 요청 최소화)
10. [ ] Cloudflare Pages 배포(`*.pages.dev`), 면책 문구, 개인정보 처리방침, 분석(입력값 제외)

## 다음 세션 메모
- **다음 세션 시작점 (2026-11-26):** 출시 전 작업 1~5단계 완료(테스트 136개), 6단계 GitHub push·CI 통과. 남은 것은 Cloudflare Pages 연결(사용자가 주말에 본인 브라우저에서 진행 예정, 앱 안 브라우저는 Cloudflare 로그인 보안 확인이 통과되지 않음) 뒤 배포 주소 점검. 레포는 2026-12-03 공개(PUBLIC)로 바뀜(README·화면 캡처는 다른 세션이 추가)
- 사용자: GitHub 비공개 레포 생성 후 알려 주면 push·CI 첫 실행을 함께 확인
- 다음 출처 재검증 예정: 2027-02 (분기, D-17). 2027년도 순자산 기준은 통계청 발표 후 바뀜
- pnpm은 `corepack enable pnpm --install-directory "$APPDATA/npm"`로 설치함 (Program Files 쓰기 권한 없음). pnpm 12.21.0
- TypeScript는 6.0으로 고정 (typescript-eslint가 TS 7 미지원). Vite 8, Vitest 5, Tailwind 4, ESLint 10
- 골든 테스트 기본 프로필: 계약 체결(상태에는 영향 없음, D-15), 지방 케이스는 `regulated: false`, R 케이스는 `computeRate(...).baseRate`로 검증, J09는 합산 5,000을 3,000+2,000으로 나눔
- 엔진 린트 규칙: `packages/rules-engine/src`에서 `Date.now()`, 인자 없는 `new Date()`, `fetch`·`window`·`document`·`localStorage` 금지

## 사용자 TODO
- [ ] KIPRIS 상표 검색으로 "집각" 확인
- [ ] `jipgak.kr` 또는 `jipgak.com` 도메인 구매
- [ ] 골든 케이스: 원문 대조는 끝남. `docs/REVIEW.md` 3번의 남은 제품 판단 1건만 확인
- [x] GitHub 원격 레포 생성 (비공개) 후 push (2026-11-26)
- [ ] Cloudflare Pages에 레포 연결 (6단계 절차)
- [ ] 개인정보 처리방침 문의처 정하기(공개 전 필수. 정하면 `screens/PrivacyPolicy.tsx`의 `CONTACT`에 넣음)

## 확인 필요 (정책·규칙)

> 선택지와 우선순위까지 정리한 목록은 `docs/REVIEW.md`에 있습니다.

- 구입자금의 "만 30세 미만 단독세대주 제외"는 신혼·예비부부에게 해당하지 않는 것으로 보고 v1에서 생략
- 구입자금 DTI 60%는 부채 입력이 없어 v1에서 `manualChecks`로 처리
- "민법상 성년 세대주"는 소스에 나이 수치가 없어 조건 대신 `manualChecks`로 안내
- 다자녀 = 만 19세 미만 자녀 3인 이상(원문 FAQ 확인). 엔진은 나이를 따지지 않고 자녀 수로 판정
- 계약일을 모르면 현행 호당 한도, 수도권 외 규제지역 모르면 LTV 80% + 안내 (D-19)
