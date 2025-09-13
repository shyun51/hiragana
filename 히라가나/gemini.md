# 히라가나 학습 프로젝트 분석 및 아이디어

## 1. `JAPANESE_GAME` 프로젝트 분석

### 개요
이 프로젝트는 웹 기반의 일본어 학습 게임으로, 현재 히라가나와 가타카나 학습 기능을 포함하고 있습니다. 히라가나 학습 부분은 글자(`text`), 단어(`word`), 그리고 자주 틀리는 항목을 모아보는 '나만의 도서관'(`library`) 기능으로 구성되어 있습니다.

### 주요 기능
- **히라가나 글자 퀴즈 (`hiragana_text`)**: 사용자가 특정 히라가나 행을 선택하여 글자 맞추기 연습을 할 수 있습니다. 연속 정답 횟수와 오답 횟수를 기록하며, 재미를 위한 '유머 모드'도 제공합니다.
- **히라가나 단어 퀴즈 (`hiragana_word`)**: 히라가나로 쓰인 일본어 단어의 뜻을 맞추는 게임입니다. 오답은 '나만의 도서관'에 자동으로 기록됩니다.
- **나만의 도서관 (`hiragana_library`)**: 5회 이상 틀린 글자와 단어를 모아 보여주는 개인화된 오답 노트입니다. 여기서 특정 항목을 삭제하거나, 이 항목들만으로 게임을 다시 시작할 수 있습니다.
- **로컬 저장소 활용 (`localStorage`)**: 사용자의 학습 진행 상황(오답 횟수, 최고 기록, 게임 모드 등)을 브라우저의 `localStorage`에 저장하여, 재방문 시에도 학습 데이터를 유지합니다.

### 파일 구조
- `main/`: 히라가나 학습의 메인 페이지. 글자 게임과 단어 게임으로 이동하는 링크를 제공합니다.
- `text/`: 히라가나 **글자**를 학습하는 퀴즈 게임 관련 파일이 있습니다.
- `word/`: 히라가나 **단어**를 학습하는 퀴즈 게임 관련 파일이 있습니다.
- `library/`: **오답 노트** 역할을 하는 '나만의 도서관' 관련 파일이 있습니다.
- `common/`: 프로젝트 전반에서 사용되는 공통 CSS 스타일과 JavaScript 함수가 있습니다.

### 코드 분석
- **`hiragana_text.js`**: 글자 퀴즈의 핵심 로직을 담당합니다. `hiragana_text_data.js`에서 퀴즈 데이터를 가져와 상태 관리, DOM 조작, 사용자 입력 처리 등을 수행합니다.
- **`hiragana_word.js`**: 단어 퀴즈의 로직을 담당하며, `hiragana_word_data.js`를 데이터 소스로 사용합니다.
- **`hiragana_library.js`**: `localStorage`에 저장된 오답 데이터를 읽어와 '나만의 도서관' 화면을 구성합니다.
- **`*_data.js` 파일**: 각 퀴즈에 필요한 글자, 단어, 정답 데이터를 배열 형태로 저장하고 있어, 데이터베이스와 유사한 역할을 합니다.
- **CSS 파일**: Flexbox와 Grid를 활용하여 현대적이고 반응형 레이아웃을 잘 구현했습니다. 모바일 환경에서도 사용성이 좋습니다.

## 2. `archive` 디렉토리 분석
이 디렉토리에는 히라가나 퀴즈의 이전 버전으로 보이는 파일들이 존재합니다. `JAPANESE_GAME` 프로젝트에 비해 기능과 UI가 단순하며, 모든 기능이 단일 파일(html, js, css)에 통합되어 있는 구조입니다. 현재 프로젝트가 어떻게 발전했는지 엿볼 수 있는 좋은 자료입니다.

## 3. `hiragana_adsense_guide.md` 분석
웹사이트를 구글 애드센스(AdSense)로 수익화하기 위한 구체적인 가이드 문서입니다. 콘텐츠 추가, 필수 페이지(소개, 문의, 개인정보처리방침) 생성, 사이트 구조 개선, 광고 위치 준비 등 명확한 실행 계획을 제시합니다. 또한, 랭킹 시스템과 같은 동적 기능 구현을 위해 PaaS, 서버리스, VPS 등 다양한 백엔드 배포 옵션을 장단점과 함께 상세히 비교 분석하고 있어 기술적인 확장 방향을 제시하는 훌륭한 가이드입니다.

## 4. 아이디어 및 제안

### 코드 개선
- **컴포넌트 기반 아키텍처 도입**: 웹 컴포넌트(Web Components)나 Lit과 같은 가벼운 라이브러리를 사용하여 UI를 재사용 가능한 컴포넌트로 분리하면 코드의 구조와 유지보수성을 크게 향상시킬 수 있습니다.
- **상태 관리 개선 (Simple State Management 패턴 도입)**:
  - **현황**: 현재 각 게임(`hiragana_text.js`, `hiragana_word.js`, `hiragana_library.js`)이 개별적으로 `localStorage`를 직접 읽고 쓰면서 상태를 관리하고 있습니다. 이 방식은 기능이 적을 때는 간단하지만, 애플리케이션이 복잡해질수록 데이터의 일관성을 유지하기 어렵고, 상태 변화를 추적하기 힘들어집니다.
  - **제안**: `common/js/state.js`와 같은 중앙 상태 관리 모듈을 만듭니다. 이 모듈은 애플리케이션의 모든 공유 상태(예: 오답 횟수, 최고 기록, 현재 게임 모드 등)를 하나의 객체로 관리합니다.
  - **구현 아이디어**:
    1. **`state.js` 생성**:
        ```javascript
        // common/js/state.js

        // 애플리케이션의 모든 상태를 담는 중앙 객체
        const state = {
            hiraganaTextWrongCounts: {},
            hiraganaWordWrongCounts: {},
            bestStreak: 0,
            // ... 기타 필요한 상태들
        };

        // 상태를 변경하는 유일한 통로가 될 함수들
        export function loadState() {
            state.hiraganaTextWrongCounts = JSON.parse(localStorage.getItem('hiraganaTextWrongCounts') || '{}');
            state.hiraganaWordWrongCounts = JSON.parse(localStorage.getItem('hiraganaWordWrongCounts') || '{}');
            state.bestStreak = parseInt(localStorage.getItem('bestStreak')) || 0;
        }

        export function saveState() {
            localStorage.setItem('hiraganaTextWrongCounts', JSON.stringify(state.hiraganaTextWrongCounts));
            localStorage.setItem('hiraganaWordWrongCounts', JSON.stringify(state.hiraganaWordWrongCounts));
            localStorage.setItem('bestStreak', state.bestStreak);
        }

        export function addWrongAnswer(type, key) {
            const target = type === 'text' ? state.hiraganaTextWrongCounts : state.hiraganaWordWrongCounts;
            target[key] = (target[key] || 0) + 1;
            saveState(); // 상태 변경 후 즉시 저장
        }

        export function getState() {
            return { ...state }; // 외부에서 직접 수정하지 못하도록 복사본을 반환
        }
        ```
    2. **각 게임 로직 리팩토링**:
        - 기존의 `localStorage.getItem(...)` 이나 `JSON.parse(...)` 대신, `state.js`에서 필요한 상태를 가져와 사용합니다.
        - 상태를 변경할 때는 `addWrongAnswer()`와 같은 전용 함수를 호출합니다.
        ```javascript
        // hiragana_text.js (예시)
        import { addWrongAnswer, getState, loadState } from '../../common/js/state.js';

        document.addEventListener("DOMContentLoaded", function() {
            loadState(); // 앱 시작 시 상태 로드
            const currentState = getState();
            // ...
            
            function checkAnswer() {
                // ... 오답 처리 로직
                if (isWrong) {
                    const key = gameState.currentCharacter.char + '|' + gameState.currentCharacter.answers[0];
                    addWrongAnswer('text', key); // 중앙 상태 관리 함수 호출
                }
            }
        });
        ```
  - **기대 효과**:
    - **중앙화**: 상태 로직이 한 곳에 모여있어 코드를 이해하고 수정하기 쉬워집니다.
    - **예측 가능성**: 상태가 언제, 어떻게, 왜 변하는지 명확하게 추적할 수 있습니다.
    - **유지보수성 향상**: `localStorage`의 키 이름 변경이나 데이터 구조 변경이 필요할 때 `state.js` 파일만 수정하면 되므로 유지보수가 용이해집니다.
- **빌드 프로세스 도입**: Vite나 Parcel 같은 최신 빌드 도구를 도입하여 JavaScript와 CSS 파일을 하나로 묶고 최적화하면, 웹사이트의 로딩 성능을 향상시킬 수 있습니다.

### 새로운 기능
- **가타카나 학습 완성**: 현재 파일 구조에 이미 `katakana` 디렉토리가 준비되어 있으므로, 히라가나와 동일한 구조로 가타카나 글자/단어/도서관 기능을 완성하여 학습 범위를 확장할 수 있습니다.
- **사용자 계정 시스템**: `hiragana_adsense_guide.md`에서 제안된 것처럼 사용자 계정 시스템을 도입하면, 사용자가 여러 기기에서 자신의 학습 진행 상황을 동기화할 수 있습니다. 이를 위해서는 백엔드와 데이터베이스 구축이 필요합니다.
- **게이미피케이션 강화**: 학습 동기를 부여하기 위해 뱃지, 랭킹 보드, 일일 도전 과제 등 다양한 게임 요소를 추가하여 사용자 참여를 유도할 수 있습니다.
- **사운드 피드백**: 정답/오답 시 효과음을 추가하여 사용자에게 즉각적이고 재미있는 피드백을 제공할 수 있습니다.

### UI/UX 개선
- **시각적 피드백 강화**: 사용자의 액션(정답, 오답, 버튼 클릭 등)에 대해 더 풍부한 애니메이션과 트랜지션을 적용하여 상호작용 경험을 향상시킬 수 있습니다.
- **웹 접근성 향상**: 모든 사용자가 불편 없이 이용할 수 있도록 ARIA 속성을 추가하고, 명확한 색상 대비를 사용하는 등 웹 접근성 표준을 준수할 것을 제안합니다.
- **테마 기능**: 사용자가 자신의 취향에 맞게 라이트/다크 모드 등 웹사이트의 테마를 변경할 수 있는 기능을 추가하여 개인화된 경험을 제공할 수 있습니다.

---

### 부록: Simple State Management(SSM) 도입의 현실성 분석

#### 구현 난이도: 낮음 (Low)

이 작업은 복잡한 알고리즘이나 새로운 기술 스택을 배우는 것이 아니라, **기존 코드를 체계적으로 정리하는 리팩토링**에 가깝습니다.

- **새로운 라이브러리 불필요**: Redux나 MobX 같은 복잡한 상태 관리 라이브러리를 사용하는 것이 아닙니다. 이미 프로젝트에서 사용하고 있는 **순수 JavaScript 모듈 패턴**을 그대로 활용합니다.
- **명확한 작업 범위**: 해야 할 일이 '`localStorage`를 직접 호출하는 코드를 찾아 중앙 관리 함수로 교체한다'로 매우 명확합니다.
- **반복적인 작업**: `hiragana_text.js`, `hiragana_word.js`, `hiragana_library.js` 세 파일에서 `localStorage.getItem`, `localStorage.setItem`을 사용하는 부분을 찾아 `state.js`의 함수로 대체하는 과정이 반복됩니다. 개념적으로 어렵기보다는 다소 기계적인 작업입니다.

#### 예상 소요 시간: 약 2~4시간

숙련도에 따라 차이가 있겠지만, 프로젝트 구조에 익숙한 개발자라면 충분히 반나절 안에 완료할 수 있는 작업입니다.

- **`state.js` 모듈 생성 (약 30분 ~ 1시간)**
- **기존 코드 리팩토링 (약 1시간 ~ 2시간)**
- **테스트 및 디버깅 (약 30분 ~ 1시간)**

#### 결론: 할 만한가? -> 네, 적극 추천합니다.

이 작업은 **'낮은 비용으로 높은 효율을 얻는'** 전형적인 좋은 리팩토링입니다.

- **단기적 비용**: 2~4시간 정도의 시간 투자.
- **장기적 이점**:
  - **미래의 개발 시간이 대폭 단축됩니다.** 가타카나 퀴즈, 새로운 게임 모드 등 새로운 기능을 추가할 때 상태 관리가 훨씬 쉬워져 개발 속도가 빨라집니다.
  - **버그 발생률이 줄어듭니다.** 데이터 관리가 한 곳에서 이루어지므로 데이터 불일치와 같은 버그를 예방할 수 있습니다.
  - **코드 품질이 향상됩니다.** 프로젝트가 훨씬 더 구조화되고 전문적으로 보이며, 다른 사람이 코드를 이해하기도 쉬워집니다.

**요약: 지금 몇 시간 투자해서 앞으로의 개발과 유지보수에 드는 수십 시간을 아낄 수 있는 매우 가치 있는 작업입니다.**

---

### 부록 2: Git 브랜치를 이용한 테스트/본 서버 분리

`develop` 브랜치를 생성하여 테스트 환경을 분리했습니다. 앞으로 모든 개발 작업은 `develop` 브랜치에서 진행한 후, 기능이 안정화되면 `main` 브랜치로 병합하여 실제 서비스에 배포하는 워크플로우를 따릅니다.

- **`main` 브랜치**: 실제 사용자가 이용하는 **본 서버**
- **`develop` 브랜치**: 새로운 기능을 개발하고 테스트하는 **테스트 서버**
