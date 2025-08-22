# Weather Menu Recommender - 작업 가이드

## 목차
1. [[프로젝트 시작하기](#프로젝트-시작하기)]
2. [[프로젝트 구조 이해하기](#프로젝트-구조-이해하기)]
3. [[Redux Toolkit 기초](#redux-toolkit-기초)]
4. [[팀원별 작업 가이드](#팀원별-작업-가이드)]
5. [[Git 협업 워크플로우](#git-협업-워크플로우)]
6. [[자주 묻는 질문](#자주-묻는-질문)]

---

## 프로젝트 시작하기

### 1. 리포지토리 클론 및 실행

```bash
# 1. 리포지토리 클론
git clone https://github.com/naru0000/weather-menu-recommender.git
cd weather-menu-recommender

# 2. 의존성 설치 (Tailwind CSS, Redux Toolkit 등 모든 패키지 자동 설치)
npm install

# 3. 개발 서버 실행
npm run dev

# 4. 브라우저에서 http://localhost:5173 접속하여 확인
```

### 2. 브랜치 확인 및 설정

```bash
# 모든 브랜치 확인
git branch -a

# develop 브랜치로 이동
git checkout develop

# 최신 상태로 업데이트
git pull origin develop
```

---

## 프로젝트 구조 이해하기

### 현재 완성된 구조

```
weather-menu-recommender/
├── src/
│   ├── App.jsx                    # 메인 애플리케이션
│   ├── main.jsx                   # 애플리케이션 진입점
│   ├── index.css                  # Tailwind CSS 설정 완료
│   ├── app/
│   │   └── store.js               # Redux store 기본 구조
│   ├── features/                  # 기능별 폴더 (기본 틀 완성)
│   │   ├── weather/               # 팀원 A 담당
│   │   │   ├── weatherSlice.js    # 기본 틀만 있음
│   │   │   └── WeatherSelector.jsx # 기본 틀만 있음
│   │   ├── temperature/           # 팀원 B 담당
│   │   │   ├── temperatureSlice.js # 기본 틀만 있음
│   │   │   └── TemperatureSelector.jsx # 기본 틀만 있음
│   │   ├── menu/                  # 팀원 B 담당
│   │   │   ├── menuSlice.js       # 기본 틀만 있음
│   │   │   ├── menuData.js        # 메뉴 데이터 (새로 생성)
│   │   │   └── MenuRecommender.jsx # 기본 틀만 있음
│   │   └── history/               # 팀원 C 담당
│   │       ├── historySlice.js    # 기본 틀만 있음
│   │       └── HistoryList.jsx    # 기본 틀만 있음
│   └── utils/                     # 팀원 C가 생성할 예정
│       └── localStorage.js        # localStorage 헬퍼
├── public/                        # 정적 파일들
├── postcss.config.js              # PostCSS 설정 (Tailwind 포함)
├── tailwind.config.js             # Tailwind 설정 (프로젝트 색상 테마 포함)
├── package.json                   # 모든 의존성 설치 완료
└── README.md
```

### 📁 파일 import 방식 가이드

프로젝트에서는 **간단하고 명확한 import 방식**을 사용합니다. 복잡한 구조 대신 직접적인 경로를 사용해서 어디서 뭘 가져오는지 쉽게 알 수 있도록 했습니다.

**기본 규칙:**
- 같은 폴더의 파일: `./파일명` 
- 다른 폴더의 파일: `../폴더명/파일명` 또는 `./features/폴더명/파일명`
- 헷갈릴 때는 VS Code의 자동완성 기능을 활용하세요!

**팀원별 주요 import:**
- **팀원 A**: WeatherSelector에서 `./weatherSlice` import
- **팀원 B**: MenuRecommender에서 `./menuSlice`, `./menuData` import  
- **팀원 C**: HistoryList에서 `./historySlice`, store.js에서 모든 slice들 import

### 개발 환경 완료 사항
- ✅ Vite + React 18 설정
- ✅ Redux Toolkit 설치 및 기본 구조
- ✅ Tailwind CSS 3.x 안정버전 설정
- ✅ ESLint, Prettier 개발 도구 구성
- ✅ VS Code 설정 (탭 크기 4, 자동 포맷팅)
- ✅ 시안 이미지 기반 HTML 구조 완성

---

## Redux Toolkit 기초

### Redux가 무엇인가요?

Redux는 **전역 상태 관리** 라이브러리입니다. 여러 컴포넌트가 공유해야 하는 데이터를 한 곳에서 관리합니다.

**이 프로젝트에서의 예시:**
- 날씨 선택 버튼에서 선택한 값 → 메뉴 추천 컴포넌트에서 사용
- 온도 선택 버튼에서 선택한 값 → 메뉴 추천 로직에서 조합 사용
- 추천받은 메뉴 → 히스토리에 저장

### 기본 구조 이해하기

```javascript
// slice 파일의 기본 구조 (weatherSlice.js 예시)
import { createSlice } from '@reduxjs/toolkit'

const weatherSlice = createSlice({
  name: 'weather',        // slice 이름
  initialState: {         // 초기 상태
    // TODO: 여기에 필요한 상태들을 정의하세요
    // 힌트: 선택된 날씨를 저장할 변수가 필요합니다
  },
  reducers: {             // 상태를 변경하는 함수들
    // TODO: 날씨를 설정하는 액션을 만드세요
    // TODO: 날씨 선택을 초기화하는 액션을 만드세요
  }
})

// 액션과 리듀서를 export
export const { /* 액션들 */ } = weatherSlice.actions
export default weatherSlice.reducer
```

### 컴포넌트에서 Redux 사용하기

```javascript
// 컴포넌트에서 Redux 사용 패턴
import { useSelector, useDispatch } from 'react-redux'
// import { 필요한 액션들 } from './slice파일'

function MyComponent() {
  // 1. Redux 상태 읽어오기
  const 상태값 = useSelector(state => /* TODO: 어떤 상태를 가져올까요? */)
  
  // 2. 액션을 실행할 수 있는 함수 가져오기
  const dispatch = useDispatch()

  // 3. 이벤트 핸들러에서 액션 실행하기
  const handleClick = (value) => {
    // TODO: dispatch를 사용해서 액션을 실행하세요
  }

  return (
    <div>
      {/* TODO: 버튼을 만들고 onClick 이벤트를 연결하세요 */}
      {/* 힌트: 선택된 상태에 따라 다른 스타일을 적용해보세요 */}
    </div>
  )
}
```

---

## 팀원별 작업 가이드

### 팀원 A: 날씨 선택 기능

**담당 브랜치:** `feature/weather-setup`

**담당 기능:**
- weatherSlice 완성
- WeatherSelector 컴포넌트 완성
- 날씨별 배경 변경 로직

**작업 순서:**

```bash
# 1. feature 브랜치 생성
git checkout develop
git checkout -b feature/weather-setup
git push -u origin feature/weather-setup
```

**주요 작업:**

1. **weatherSlice 완성** (`src/features/weather/weatherSlice.js`)
   - **초기 상태 설계**: 선택된 날씨를 어떻게 저장할지 생각해보세요
     - 힌트: null(초기값), 'blur'(흐린날), 'sun'(햇빛쨍쨍), 'rain'(비오는날)
   - **필요한 액션들 정의**: 어떤 동작이 필요한지 생각해보세요
     - 힌트: 날씨 선택하기, 선택 초기화하기
   - **리듀서 함수 작성**: 각 액션이 상태를 어떻게 변경할지 구현하세요

2. **WeatherSelector 컴포넌트 완성**
   - **useSelector 사용**: Redux에서 현재 선택된 날씨 가져오기
   - **useDispatch 사용**: 버튼 클릭 시 날씨 선택 액션 실행하기
   - **조건부 스타일링**: 선택된 버튼과 선택되지 않은 버튼 구분하기
   - App.jsx의 기존 HTML 구조를 참고하세요

3. **날씨별 배경 변경 로직**
   - App.jsx에서 날씨 상태를 읽어와서 배경색 변경
   - tailwind.config.js에 정의된 색상 활용
   - 조건부 클래스명 적용 방법 학습

**학습 포인트:**
- createSlice의 구조와 사용법
- useSelector와 useDispatch 사용법
- Redux DevTools로 상태 변화 확인하기

**참고사항:**
- 기존 App.jsx에 이미 HTML 구조가 완성되어 있습니다
- Tailwind CSS가 이미 설정되어 있어 바로 사용 가능합니다

### 팀원 B: 온도 선택 + 메뉴 추천 기능

**담당 브랜치:** `feature/temperature-menu`

**담당 기능:**
- temperatureSlice, menuSlice 완성
- TemperatureSelector, MenuRecommender 컴포넌트 완성
- 날씨+온도 조합별 메뉴 데이터와 추천 로직

**작업 순서:**

```bash
# 1. feature 브랜치 생성
git checkout develop
git checkout -b feature/temperature-menu
git push -u origin feature/temperature-menu
```

**주요 작업:**

1. **메뉴 데이터 구성** (`src/features/menu/menuData.js` 새로 생성)
   - **데이터 구조 설계**: 날씨+온도 조합을 어떻게 표현할지 생각해보세요
   - **메뉴 정보**: 각 메뉴에 어떤 정보가 필요한지 고려하세요 (음식명, 이미지 등)
   - **export 설정**: 다른 파일에서 import할 수 있도록 설정하세요

2. **temperatureSlice 완성**
   - **상태 구조**: 온도 선택 상태를 어떻게 관리할지 설계하세요
   - **액션 정의**: 필요한 동작들을 생각해보세요
   - weatherSlice를 참고해서 비슷한 패턴으로 작성하세요

3. **menuSlice 완성**
   - **추천 메뉴 상태**: 현재 추천된 메뉴 정보를 어떻게 저장할지 고려하세요
   - **랜덤 추천 로직**: 날씨+온도 조합에 따른 메뉴 선택 알고리즘 구현
   - **특별한 경우들 처리**:
     - 아무것도 선택하지 않은 경우는 어떻게 할까요?
     - 날씨만 선택했거나 온도만 선택한 경우는?
   - Math.random() 활용 방법 학습

4. **컴포넌트 완성**
   - **TemperatureSelector**: 추운날/더운날 선택 UI
   - **MenuRecommender**: 추천 버튼과 결과 표시 UI
   - **다른 slice 상태 활용**: useSelector로 날씨 상태도 함께 사용하기
   - **액션 연결**: 사용자 이벤트와 Redux 액션 연결하기

**학습 포인트:**
- 여러 slice 간의 데이터 연동 방법
- 복잡한 조건부 로직 구현
- 랜덤 선택 알고리즘

### 팀원 C: 히스토리 관리 + 통합

**담당 브랜치:** `feature/history-ui`

**담당 기능:**
- historySlice 완성 및 Redux store 설정
- HistoryList 컴포넌트, localStorage 연동
- 전체 App.jsx 통합 및 스타일링

**작업 순서:**

```bash
# 1. feature 브랜치 생성
git checkout develop
git checkout -b feature/history-ui
git push -u origin feature/history-ui
```

**주요 작업:**

1. **Redux store 설정 완성** (`src/app/store.js`)
   - **reducer 연결**: 모든 slice들을 store에 연결하는 방법 학습
   - **키 이름 설계**: 각 slice에 어떤 이름을 부여할지 고려
   - configureStore 사용법 익히기

2. **localStorage 유틸리티** (`src/utils/localStorage.js` 새로 생성)
   - **데이터 저장/로드 함수**: localStorage 사용 패턴 학습
   - **JSON 변환**: 객체와 문자열 간 변환 처리
   - **에러 처리**: try-catch를 사용한 안전한 처리
   - **키 이름 관리**: 일관된 키 이름 사용

3. **historySlice 완성**
   - **히스토리 데이터 구조**: 추천 기록을 어떻게 저장할지 설계
     - 힌트: 메뉴명, 추천시간, 선택한 조건 등
   - **localStorage 연동**: 초기 로드와 상태 변경 시 저장 로직
   - **필요한 액션들**: 기록 추가, 개별 삭제, 전체 삭제 등
   - 상태 변경 시마다 localStorage에 동기화하는 방법 고민

4. **HistoryList 컴포넌트 완성**
   - **데이터 표시**: Redux 상태에서 히스토리 읽어와서 목록으로 표시
   - **삭제 기능**: 각 기록의 삭제 버튼과 전체 삭제 버튼
   - **빈 상태 처리**: 히스토리가 없을 때 표시할 내용

5. **App.jsx 통합 작업**
   - **Provider 설정**: main.jsx에 Redux Provider 추가
   - **컴포넌트 교체**: HTML 구조를 실제 컴포넌트로 교체
   - **import 경로**: 각 컴포넌트들의 올바른 import 설정
   - **자동 히스토리 추가**: 메뉴 추천 완료 시 히스토리에 자동 저장되도록 연동

**학습 포인트:**
- Redux store의 전체 구조 이해
- localStorage와 Redux 상태 동기화
- 여러 컴포넌트를 하나의 앱으로 통합하는 방법

**중요한 순서:**
1. 먼저 store 설정을 완료해야 다른 팀원들이 Redux 테스트 가능
2. 다른 팀원들의 작업 완료 후 통합 작업 진행

---

## Git 협업 워크플로우

### 기본 작업 흐름

**1. 작업 시작 전 (매번 필수)**
```bash
git checkout develop
git pull origin develop
git checkout feature/내-브랜치명
git merge develop  # 충돌 발생시 해결 필요
```

**2. 작업 중 커밋**
```bash
git status
git add .
git commit -m "feat: 날씨 선택 컴포넌트 Redux 연동 완료"
git push origin feature/내-브랜치명
```

**3. Pull Request 생성**
- **base**: `develop` ← **compare**: `feature/내-브랜치명`
- 제목: `[DAY-N] 기능명 구현`
- 완성된 기능과 테스트 방법 설명

### 개발 순서 (중요!)

1. **팀원 C**: Redux store 기본 설정 먼저 완료
2. **팀원 A, B**: store 설정 완료 후 병렬 작업
3. **팀원 C**: 다른 팀원들 완료 후 통합 작업

---

## 자주 묻는 질문

### Q1: Tailwind CSS 스타일이 적용되지 않아요.

**A:** 다음을 확인하세요:
1. `src/index.css`에 Tailwind 지시문이 있는지 확인
2. App.jsx에서 CSS 파일을 import 했는지 확인
3. 개발 서버 재시작: `npm run dev`

### Q2: Redux 상태가 업데이트되지 않아요.

**A:** 체크리스트:
1. store.js에 해당 slice가 연결되어 있는지 확인
2. useSelector 경로가 올바른지 확인
3. dispatch로 액션을 올바르게 호출했는지 확인
4. Redux DevTools로 액션 실행 여부 확인

### Q3: 다른 팀원 코드와 충돌이 발생하면?

**A:** 
```bash
git status  # 충돌 파일 확인
# VS Code에서 충돌 부분 수정
git add .
git commit -m "resolve: develop 브랜치 충돌 해결"
```

### Q4: 메뉴 데이터를 어떻게 구성해야 하나요?

**A:** 데이터 구조를 직접 설계해보세요:
- 날씨와 온도 조합을 어떻게 표현할지 고민해보세요
- 각 메뉴에 어떤 정보가 필요한지 생각해보세요
- 랜덤 선택을 위해 어떤 형태가 좋을지 고려해보세요

### Q5: localStorage는 어떻게 사용하나요?

**A:** 기본 패턴을 학습해보세요:
1. 브라우저 개발자 도구에서 확인하는 방법
2. JSON 형태로 저장/로드하는 방법
3. 에러가 발생할 수 있는 상황과 처리 방법

---

## 개발 진행 체크리스트

### 환경 설정 (이미 완료됨)
- ✅ 리포지토리 클론
- ✅ `npm install` (모든 패키지 자동 설치)
- ✅ Tailwind CSS 설정 완료
- ✅ Redux Toolkit 기본 구조 완료
- ✅ 기본 HTML 구조 완료

### 개발 중 (매일)
- [ ] develop 브랜치에서 최신 코드 pull
- [ ] 작업 후 의미있는 커밋
- [ ] 진행 상황 팀원들과 공유

### 기능 완성 후
- [ ] Pull Request 생성
- [ ] 팀원들 코드 리뷰
- [ ] 피드백 반영 후 merge

**성공적인 Redux 학습 프로젝트를 만들어봅시다!**