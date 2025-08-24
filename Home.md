### **GitHub Wiki: Weather Menu Recommender - 작업 가이드**

## 목차

1.  **[[프로젝트 시작하기]](#1-프로젝트-시작하기)**
    * [[1.1. 리포지토리 클론 및 실행]](#11-리포지토리-클론-및-실행)
    * [[1.2. 브랜치 확인 및 설정]](#12-브랜치-확인-및-설정)
2.  **[[프로젝트 구조 이해하기]](#2-프로젝트-구조-이해하기)**
    * [[2.1. 실제 확정된 구조 (타입별 폴더)]](#21-실제-확정된-구조-타입별-폴더)
    * [[2.2. 타입별 폴더 구조의 import 패턴]](#22-타입별-폴더-구조의-import-패턴)
3.  **[[Redux Toolkit 기초]](#3-redux-toolkit-기초)**
    * [[3.1. Redux가 무엇인가요?]](#31-redux가-무엇인가요)
    * [[3.2. 기본 slice 작성 패턴 (중요!)]](#32-기본-slice-작성-패턴-중요)
    * [[3.3. 컴포넌트에서 Redux 사용하기]](#33-컴포넌트에서-redux-사용하기)
4.  **[[팀원별 작업 가이드]](#4-팀원별-작업-가이드)**
    * [[4.1. 팀원 A: 날씨 선택 기능]](#41-팀원-a-날씨-선택-기능)
    * [[4.2. 팀원 B: 온도 선택 + 메뉴 추천 기능]](#42-팀원-b-온도-선택--메뉴-추천-기능)
    * [[4.3. 팀원 C: 히스토리 관리 + localStorage 연동]](#43-팀원-c-히스토리-관리--localstorage-연동)
5.  **[[Git 협업 워크플로우]](#5-git-협업-워크플로우)**
    * [[5.1. 기본 작업 흐름]](#51-기본-작업-흐름)
    * [[5.2. 커밋 메시지 규칙]](#52-커밋-메시지-규칙)
6.  **[[자주 묻는 질문 (FAQ)]](#6-자주-묻는-질문-faq)**
7.  **[[개발 진행 체크리스트]](#7-개발-진행-체크리스트)**
8.  **[[최종 목표 달성 지표]](#8-최종-목표-달성-지표)**
9.  **[[추가 학습 자료]](#9-추가-학습-자료)**
    * [[9.1. Redux 공식 문서]](#91-redux-공식-문서)

-----

## 1. 프로젝트 시작하기

### 1.1. 리포지토리 클론 및 실행

```bash
# 1. 리포지토리 클론
git clone https://github.com/naru0000/weather-menu-recommender.git
cd weather-menu-recommender

# 2. 의존성 설치 (매우 중요!)
npm install

# 3. 개발 서버 실행
npm run dev

# 4. 브라우저에서 http://localhost:5173 접속하여 확인
```

> **⚠️ 중요:** `npm install` 명령어는 `package.json` 파일에 명시된 모든 필수 패키지(React, Redux, Prettier, Tailwind CSS 등)를 `node_modules` 폴더에 설치합니다. **만약 `Cannot find module 'prettier'` 같은 오류가 발생한다면, 이 단계를 건너뛰었을 가능성이 높습니다.**

### 1.2. 브랜치 확인 및 설정

```bash
# 모든 브랜치 확인
git branch -a

# develop 브랜치로 이동
git checkout develop

# 최신 상태로 업데이트
git pull origin develop
```

-----

## 2. 프로젝트 구조 이해하기

### 2.1. 실제 확정된 구조 (타입별 폴더)

```
weather-menu-recommender/
├── src/
│   ├── App.jsx                     # 메인 애플리케이션
│   ├── main.jsx                    # 애플리케이션 진입점
│   ├── app/
│   │   └── store.js                # Redux store 설정
│   ├── features/                   # 기능별 폴더
│   │   ├── components/             # UI 컴포넌트만 모음
│   │   │   ├── HistoryList.jsx
│   │   │   ├── MenuRecommender.jsx
│   │   │   ├── TemperatureSelector.jsx
│   │   │   └── WeatherSelector.jsx
│   │   ├── data/                   # 정적 데이터
│   │   │   └── menuData.json       # 메뉴 데이터 (19개 메뉴)
│   │   └── slice/                  # Redux 로직만 모음
│   │       ├── historySlice.js
│   │       ├── menuSlice.js
│   │       ├── temperatureSlice.js
│   │       └── weatherSlice.js
│   └── utils/                      
│       └── localStorage.js         # localStorage 헬퍼
├── package.json
└── tailwind.config.js              # Tailwind CSS 설정
```

### 2.2. 타입별 폴더 구조의 import 패턴

**`store.js`에서 각 slice를 불러올 때:**

```javascript
// 현재 위치: src/app/store.js
// ../ => src/app/ 에서 src/ 로 이동
// features/slice/weatherSlice => 최종 경로: src/features/slice/weatherSlice.js

import weatherReducer from '../features/slice/weatherSlice'
import temperatureReducer from '../features/slice/temperatureSlice'
import menuReducer from '../features/slice/menuSlice'
import historyReducer from '../features/slice/historySlice'
```

**UI 컴포넌트에서 slice의 액션을 불러올 때:**

```javascript
// 현재 위치: src/features/components/WeatherSelector.jsx
// ../ => src/features/components/ 에서 src/features/ 로 이동
// slice/weatherSlice => 최종 경로: src/features/slice/weatherSlice.js

import { setWeather } from '../slice/weatherSlice'
```

**메뉴 데이터 불러올 때:**

```javascript
// 현재 위치: src/features/components/MenuRecommender.jsx
// ../data/menuData.json => 최종 경로: src/features/data/menuData.json

import menuData from '../data/menuData.json'
```

-----

## 3. Redux Toolkit 기초

### 3.1. Redux가 무엇인가요?

Redux는 **전역 상태 관리** 라이브러리입니다. 여러 컴포넌트가 공유하는 데이터(예: 선택된 날씨, 추천 히스토리)를 한 곳에서 중앙 관리하여 앱의 데이터 흐름을 예측 가능하게 만듭니다.

### 3.2. 기본 slice 작성 패턴 (중요!)

`slice.js` 파일은 아래의 완전한 구조를 따라야 합니다. `export` 구문을 빠뜨리면 오류가 발생합니다.

```javascript
import { createSlice } from '@reduxjs/toolkit'

// 1. 초기 상태(initialState) 정의
const initialState = {
    selected: null,
}

// 2. createSlice로 slice 생성
const exampleSlice = createSlice({
  name: 'example', // 이 slice를 식별하는 이름
  initialState,
  // 3. reducers: 상태를 어떻게 바꿀지에 대한 함수들 (액션)
  reducers: {
    setSelection: (state, action) => {
        state.selected = action.payload
    },
    clearSelection: (state) => {
        state.selected = null
    },
  },
})

// 4. 컴포넌트에서 사용할 액션들을 export
export const { setSelection, clearSelection } = exampleSlice.actions

// 5. store에서 slice를 등록할 수 있도록 reducer를 default export (필수!)
export default exampleSlice.reducer
```

### 3.3. 컴포넌트에서 Redux 사용하기

```javascript
import { useSelector, useDispatch } from 'react-redux'
// 1. 사용할 액션을 slice 파일에서 import
import { setSelection } from '../slice/exampleSlice'

function ExampleSelector() {
  // 2. useSelector로 Redux store의 상태 읽기
  const selectedValue = useSelector((state) => state.example.selected)
  // 3. useDispatch로 액션을 실행할 수 있는 함수 가져오기
  const dispatch = useDispatch()

  const handleClick = (value) => {
    // 4. dispatch를 통해 액션 실행 -> Redux 상태 변경
    dispatch(setSelection(value))
  }

  return (
    <div>
        <button onClick={() => handleClick('value1')}>선택 1</button>
        <p>현재 선택: {selectedValue}</p>
    </div>
  )
}
```

-----

## 4. 팀원별 작업 가이드

### 4.1. 팀원 A: 날씨 선택 기능

**담당 브랜치:** `feature/weather-setup`
**담당 파일:**
  * `features/slice/weatherSlice.js`
  * `features/components/WeatherSelector.jsx`

**주요 작업:**

**🤔 생각해보세요:**
  * 날씨 선택 상태를 어떻게 저장할까요? (null, 'cloudy', 'rainy', 'sunny')
  * 사용자가 할 수 있는 행동은? (날씨 선택하기, 선택 초기화하기)
  * Redux 상태를 읽고 변경하려면 컴포넌트에서 어떤 hook을 써야 할까요?
  * 선택된 버튼과 선택되지 않은 버튼을 어떻게 구분할까요?

**💡 힌트:**
  * `createSlice`의 `initialState`와 `reducers`에 어떤 것이 필요할지 위 `기본 slice 작성 패턴`을 참고해 보세요.
  * `export`는 어떻게 해야 다른 파일에서 사용할 수 있을까요?
  * `useSelector`로 현재 상태를, `useDispatch`로 액션을 실행해 보세요.
  * Tailwind CSS 클래스를 활용하여 선택된 버튼에 다른 스타일을 적용해 보세요.

### 4.2. 팀원 B: 온도 선택 + 메뉴 추천 기능

**담당 브랜치:** `feature/temperature-menu`
**담당 파일:**
  * `features/slice/temperatureSlice.js`
  * `features/slice/menuSlice.js`
  * `features/components/TemperatureSelector.jsx`
  * `features/components/MenuRecommender.jsx`

**주요 작업:**

**🤔 생각해보세요:**
  * `temperatureSlice`는 `weatherSlice`와 비슷한 구조가 될까요?
  * `menuSlice`는 현재 추천된 메뉴만 저장하면 될까요?
  * 메뉴 추천 로직은 어디에 구현해야 할까요? 날씨, 온도 상태를 어떻게 가져와서 사용할까요?
  * `menuData.json`에서 데이터를 어떻게 불러와서 필터링할까요?

**💡 힌트:**
  * `weatherSlice`를 참고해서 `temperatureSlice`를 비슷한 패턴으로 만들어보세요.
  * 메뉴 추천 로직을 위해 여러 `useSelector`를 사용해서 필요한 모든 상태(날씨, 온도 등)를 가져오세요.
  * `Math.random()`과 배열의 `length`를 활용해 랜덤 메뉴를 선택하는 함수를 만들어보세요.
  * `menuData.json`의 배열 구조를 활용해서 `filter()` 메서드로 조건에 맞는 메뉴들을 골라내세요.

### 4.3. 팀원 C: 히스토리 관리 + localStorage 연동

**담당 브랜치:** `feature/history-integration`
**담당 파일:**
  * `features/slice/historySlice.js`
  * `features/components/HistoryList.jsx`
  * `app/store.js` (Redux store 설정)
  * `utils/localStorage.js` (localStorage 헬퍼 함수)

**주요 작업:**

**🤔 생각해보세요:**
  * 모든 slice를 하나의 `store`에 어떻게 연결할까요?
  * `localStorage`에 데이터를 저장하고 불러오려면 어떻게 해야 할까요? JSON 형태로 변환이 필요할까요?
  * 히스토리는 어떤 데이터 구조(예: 배열)로 저장하는 게 좋을까요?
  * `main.jsx`에서 `Provider`는 어떻게 설정해야 할까요?

**💡 힌트:**
  * `configureStore`의 `reducer` 객체에 각 slice를 연결해 보세요.
  * `localStorage.setItem()`과 `getItem()`, 그리고 `JSON.stringify()`와 `JSON.parse()`를 활용해 보세요.
  * 초기 상태를 `localStorage`에서 불러오도록 `initialState`를 설정할 수 있습니다.
  * 배열 메서드(push, filter 등)를 활용하여 데이터를 관리하는 reducer를 만들어보세요.

-----

## 5. Git 협업 워크플로우

### 5.1. 기본 작업 흐름

**1. 작업 시작 전 (매번 필수)**

```bash
git checkout develop
git pull origin develop
git checkout feature/내-브랜치명
git merge develop
```

**2. 작업 중 커밋**

```bash
git add .
git commit -m "feat: 날씨 선택 컴포넌트 Redux 연동 완료"
git push origin feature/내-브랜치명
```

**3. Pull Request 생성**

  * **base**: `develop` ← **compare**: `feature/내-브랜치명`
  * 제목: `[DAY-N] 기능명 구현`

### 5.2. 커밋 메시지 규칙

```bash
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 포매팅, 세미콜론 누락 등
refactor: 코드 리팩토링
chore: 빌드 업무, 패키지 매니저 설정 등
```

-----

## 6. 자주 묻는 질문 (FAQ)

### **Q1: `npm install` 후에도 `Cannot find module 'prettier'` 오류가 떠요.**

**A:** 다음을 순서대로 시도해 보세요:

1.  **VS Code 재시작:** 가장 먼저 에디터를 완전히 종료했다가 다시 켜보세요.
2.  **`package.json` 확인:** 파일 내 `devDependencies`에 `"prettier"`가 있는지 확인하세요.
3.  **직접 설치:** 만약 없다면, 터미널에 `npm install --save-dev prettier`를 입력하여 직접 설치하고 `package.json`에 추가해주세요.

### **Q2: `store.js`에서 `does not provide an export named 'default'` 오류가 발생해요.**

**A:** **100% `slice.js` 파일의 문제입니다.** 해당 slice 파일(`weatherSlice.js` 등)의 맨 마지막에 `export default slice이름.reducer` 코드가 빠져있습니다. 위의 **[[3.2. 기본 slice 작성 패턴](https://claude.ai/chat/6e588654-52ee-4597-a6ec-a014e9b2f0f7#32-%EA%B8%B0%EB%B3%B8-slice-%EC%9E%91%EC%84%B1-%ED%8C%A8%ED%84%B4-%EC%A4%91%EC%9A%94)](#32-기본-slice-작성-패턴-중요)**을 참고하여 `export` 구문을 추가하세요.

### **Q3: `import` 경로가 헷갈려요.**

**A:** **파일의 현재 위치**를 기준으로 생각하면 쉽습니다.

  * `.` (점 하나): 현재 폴더
  * `..` (점 두개): 상위 폴더 (한 단계 위로)

    **예시: `src/app/store.js`에서 `src/features/slice/weatherSlice.js`를 불러올 때**

    1.  `../` : `src/app/` -> `src/` 로 이동
    2.  `features/slice/weatherSlice` : `src` 폴더부터 경로를 이어 나감
    3.  최종 경로: `../features/slice/weatherSlice`

### **Q4: Redux 상태가 업데이트되지 않아요.**

**A:** 체크리스트:

1.  **`store.js` 등록 확인:** `configureStore`의 `reducer` 객체에 해당 slice가 올바르게 등록되었는지 확인하세요.
2.  **`useSelector` 경로 확인:** `state.slice이름.값` 형태가 맞는지 확인하세요. (예: `state.weather.selected`)
3.  **`dispatch` 호출 확인:** 컴포넌트에서 이벤트(예: `onClick`)가 발생했을 때 `dispatch(액션())`이 호출되는지 `console.log`로 확인해보세요.
4.  **Redux DevTools 확인:** 브라우저 개발자 도구의 Redux 탭에서 액션이 실행되는지, 상태가 어떻게 변하는지 직접 확인하는 것이 가장 빠릅니다.

### **Q5: `menuData.json` 파일을 어떻게 사용해야 하나요?**

**A:** JSON 파일을 import해서 JavaScript 객체처럼 사용할 수 있습니다:

```javascript
import menuData from '../data/menuData.json'

// menuData는 배열 형태입니다
// 각 메뉴 객체는 { id, name, weather, temperature, category } 구조를 가집니다

const filteredMenus = menuData.filter(menu => 
  menu.weather.includes(selectedWeather)
)
```

-----

## 7. 개발 진행 체크리스트

### 1-2일차: Redux 환경 설정

  - [ ] **팀원 C**: Redux store 설정 완료 (`app/store.js`)
  - [ ] **팀원 C**: localStorage 유틸리티 함수 작성 (`utils/localStorage.js`)
  - [ ] **전체**: 기본 환경 설정 확인 및 테스트

### 3-4일차: 기본 기능 개발

  - [ ] **팀원 A**: `weatherSlice.js` + `WeatherSelector.jsx` 완료
  - [ ] **팀원 B**: `temperatureSlice.js` + `TemperatureSelector.jsx` 완료
  - [ ] **팀원 B**: `menuSlice.js` + `MenuRecommender.jsx` 완료
  - [ ] **팀원 C**: `historySlice.js` + `HistoryList.jsx` 완료

### 5일차: 통합 테스트

  - [ ] **전체**: 모든 기본 기능 통합 테스트
  - [ ] **전체**: Redux DevTools로 상태 흐름 확인
  - [ ] **전체**: localStorage 저장/불러오기 테스트

### 6-7일차: 완성도 높이기

  - [ ] **전체**: UI/UX 개선 및 Tailwind CSS 스타일링
  - [ ] **전체**: 버그 수정 및 예외 처리
  - [ ] **전체**: README 최종 업데이트 및 배포 준비

-----

## 8. 최종 목표 달성 지표

### **기술적 성과**

  * **Redux 패턴 습득**: 4개 slice를 통한 체계적인 상태 관리 경험
  * **실전 협업 능력**: Git Flow를 통한 팀 개발 프로세스 완성
  * **데이터 영속성**: localStorage를 활용한 사용자 데이터 보존

### **포트폴리오 완성도**

  * **기본 기능**: 날씨/온도별 메뉴 추천 시스템
  * **데이터 관리**: JSON 데이터 활용 및 필터링 로직
  * **기술적 깊이**: Redux + localStorage 동기화 패턴

-----

## 9. 추가 학습 자료

### 9.1. Redux 공식 문서

  * [[Redux Toolkit 공식 가이드](https://redux-toolkit.js.org/)](https://redux-toolkit.js.org/)
  * [[Redux 패턴과 모범 사례](https://redux.js.org/style-guide/style-guide)](https://redux.js.org/style-guide/style-guide)
  * [[Tailwind CSS 공식 문서](https://tailwindcss.com/docs)](https://tailwindcss.com/docs)
  * [[Vite 공식 문서](https://vitejs.dev/guide/)](https://vitejs.dev/guide/)