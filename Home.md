# Weather Menu Recommender - 작업 가이드

## 목차
1. [[프로젝트 시작하기](https://claude.ai/chat/de357f4c-357f-49c8-9fd0-0543d29ac5e0#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)](#프로젝트-시작하기)
2. [[프로젝트 구조 이해하기](https://claude.ai/chat/de357f4c-357f-49c8-9fd0-0543d29ac5e0#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B5%AC%EC%A1%B0-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)](#프로젝트-구조-이해하기)
3. [[Redux Toolkit 기초](https://claude.ai/chat/de357f4c-357f-49c8-9fd0-0543d29ac5e0#redux-toolkit-%EA%B8%B0%EC%B4%88)](#redux-toolkit-기초)
4. [[팀원별 작업 가이드](https://claude.ai/chat/de357f4c-357f-49c8-9fd0-0543d29ac5e0#%ED%8C%80%EC%9B%90%EB%B3%84-%EC%9E%91%EC%97%85-%EA%B0%80%EC%9D%B4%EB%93%9C)](#팀원별-작업-가이드)
5. [[Git 협업 워크플로우](https://claude.ai/chat/de357f4c-357f-49c8-9fd0-0543d29ac5e0#git-%ED%98%91%EC%97%85-%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C%EC%9A%B0)](#git-협업-워크플로우)
6. [[자주 묻는 질문](https://claude.ai/chat/de357f4c-357f-49c8-9fd0-0543d29ac5e0#%EC%9E%90%EC%A3%BC-%EB%AC%BB%EB%8A%94-%EC%A7%88%EB%AC%B8)](#자주-묻는-질문)

---

## 프로젝트 시작하기

### 1. 리포지토리 클론 및 실행

```bash
# 1. 리포지토리 클론
git clone https://github.com/naru0000/weather-menu-recommender.git
cd weather-menu-recommender

# 2. 의존성 설치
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

### 현재 프로젝트 구조

```
weather-menu-recommender/
├── src/
│   ├── App.jsx                    # 메인 애플리케이션 컴포넌트
│   ├── main.jsx                   # 애플리케이션 진입점
│   ├── index.css                  # Tailwind CSS 설정
│   └── app/
│       └── store.js               # Redux store 설정 (기본 구조만 있음)
├── public/                        # 정적 파일들
├── package.json                   # 프로젝트 설정 및 의존성
└── README.md                      # 프로젝트 설명서
```

### 작업 후 완성될 구조

```
src/
├── app/
│   └── store.js                   # Redux store 설정
├── features/                      # 기능별 폴더 (팀원들이 생성)
│   ├── weather/                   # 날씨 관련 기능
│   │   ├── weatherSlice.js        # 날씨 상태 관리
│   │   ├── WeatherSelector.jsx    # 날씨 선택 컴포넌트
│   │   └── index.js               # export 모음
│   ├── menu/                      # 메뉴 관련 기능
│   │   ├── menuSlice.js           # 메뉴 상태 관리
│   │   ├── MenuRecommender.jsx    # 메뉴 추천 컴포넌트
│   │   ├── menuData.js            # 메뉴 데이터
│   │   └── index.js
│   └── history/                   # 히스토리 관련 기능
│       ├── historySlice.js        # 히스토리 상태 관리
│       ├── HistoryList.jsx        # 히스토리 목록 컴포넌트
│       └── index.js
├── utils/                         # 유틸리티 함수들
│   └── localStorage.js            # localStorage 헬퍼
├── App.jsx
└── main.jsx
```

---

## Redux Toolkit 기초

### Redux가 무엇인가요?

Redux는 **전역 상태 관리** 라이브러리입니다. 쉽게 말해서 여러 컴포넌트가 공유해야 하는 데이터를 한 곳에서 관리하는 도구입니다.

**예시:** 날씨 선택 버튼에서 선택한 값을 메뉴 추천 컴포넌트에서도 사용해야 할 때

### Redux Toolkit 핵심 개념

#### 1. Slice (슬라이스)
- 하나의 기능에 대한 상태와 액션을 모아놓은 것
- 예: `weatherSlice`는 날씨 관련 모든 것을 담당

#### 2. 기본 구조 이해하기

```javascript
// weatherSlice.js 예시
import { createSlice } from '@reduxjs/toolkit'

const weatherSlice = createSlice({
  name: 'weather',                    // 이 slice의 이름
  initialState: {                     // 초기 상태
    selectedWeather: null             // 선택된 날씨 (null, 'cold', 'hot', 'rain')
  },
  reducers: {                         // 상태를 변경하는 함수들
    setWeather: (state, action) => {
      state.selectedWeather = action.payload
    },
    clearWeather: (state) => {
      state.selectedWeather = null
    }
  }
})

// 액션들을 export (다른 곳에서 사용하기 위해)
export const { setWeather, clearWeather } = weatherSlice.actions

// reducer를 export (store에 연결하기 위해)
export default weatherSlice.reducer
```

#### 3. 컴포넌트에서 Redux 사용하기

```javascript
// WeatherSelector.jsx 예시
import { useSelector, useDispatch } from 'react-redux'
import { setWeather } from './weatherSlice'

function WeatherSelector() {
  // 상태 읽기
  const selectedWeather = useSelector(state => state.weather.selectedWeather)
  
  // 액션 실행을 위한 dispatch
  const dispatch = useDispatch()

  const handleWeatherClick = (weather) => {
    dispatch(setWeather(weather))  // 상태 변경
  }

  return (
    <div>
      <button onClick={() => handleWeatherClick('cold')}>
        추운 날
      </button>
      <button onClick={() => handleWeatherClick('hot')}>
        더운 날
      </button>
      <button onClick={() => handleWeatherClick('rain')}>
        비오는 날
      </button>
      
      <p>선택된 날씨: {selectedWeather}</p>
    </div>
  )
}
```

---

## 팀원별 작업 가이드

### 팀원 A: Redux 환경 설정

**담당 브랜치:** `feature/redux-setup`

**주요 작업:**
1. Redux store 설정 완성
2. 각 slice를 store에 연결
3. 팀원들을 위한 Redux 사용 예제 작성

**작업 순서:**

```bash
# 1. feature 브랜치 생성
git checkout develop
git checkout -b feature/redux-setup
git push -u origin feature/redux-setup
```

**src/app/store.js 수정:**
```javascript
import { configureStore } from '@reduxjs/toolkit'

// 나중에 팀원들이 만든 slice들을 여기에 import
// import weatherReducer from '../features/weather/weatherSlice'
// import menuReducer from '../features/menu/menuSlice'
// import historyReducer from '../features/history/historySlice'

export const store = configureStore({
  reducer: {
    // 팀원들이 slice를 완성하면 주석을 해제하고 추가
    // weather: weatherReducer,
    // menu: menuReducer,
    // history: historyReducer,
  },
})
```

**예제 slice 작성 (참고용):**
```javascript
// src/features/example/exampleSlice.js
import { createSlice } from '@reduxjs/toolkit'

const exampleSlice = createSlice({
  name: 'example',
  initialState: {
    value: 0
  },
  reducers: {
    increment: (state) => {
      state.value += 1
    },
    decrement: (state) => {
      state.value -= 1
    }
  }
})

export const { increment, decrement } = exampleSlice.actions
export default exampleSlice.reducer
```

### 팀원 B: 날씨 & 메뉴 기능

**담당 브랜치:** `feature/weather-menu`

**주요 작업:**
1. 날씨 선택 기능 구현
2. 메뉴 추천 기능 구현
3. 날씨별 메뉴 데이터 관리

**작업 순서:**

```bash
# 1. feature 브랜치 생성
git checkout develop
git checkout -b feature/weather-menu
git push -u origin feature/weather-menu
```

**폴더 구조 생성:**
```bash
mkdir -p src/features/weather
mkdir -p src/features/menu
```

**작업 목표:**
1. 날씨별 메뉴 데이터 구성
2. 날씨 선택 상태 관리하는 weatherSlice 작성
3. 메뉴 추천 로직을 담당하는 menuSlice 작성

**1단계: 날씨별 메뉴 데이터 작성**
- `src/features/menu/menuData.js` 파일 생성
- 추운 날, 더운 날, 비오는 날에 어울리는 메뉴들을 배열로 정리
- 각 날씨별로 5-7개 정도의 메뉴 포함
- export를 사용해서 다른 파일에서 사용할 수 있도록 설정

**2단계: weatherSlice 작성**
- `src/features/weather/weatherSlice.js` 파일 생성
- createSlice를 사용해서 slice 생성
- 초기 상태: 선택된 날씨가 없는 상태 (null)
- 필요한 액션들:
  - 날씨를 선택하는 액션
  - 날씨 선택을 초기화하는 액션

**3단계: menuSlice 작성**
- `src/features/menu/menuSlice.js` 파일 생성
- menuData를 import해서 사용
- 초기 상태: 추천된 메뉴가 없는 상태
- 필요한 액션들:
  - 날씨에 따라 랜덤으로 메뉴를 추천하는 액션
  - 추천 결과를 초기화하는 액션
- 랜덤 선택 로직: Math.random()을 활용

**참고사항:**
- Redux Toolkit의 createSlice 문법 확인
- 각 slice는 name, initialState, reducers 속성 필요
- 액션과 리듀서를 export 하는 것 잊지 말기

### 팀원 C: 히스토리 & UI

**담당 브랜치:** `feature/history-ui`

**주요 작업:**
1. 추천 히스토리 관리 기능
2. localStorage 연동
3. 모든 UI 컴포넌트 작성

**작업 순서:**

```bash
# 1. feature 브랜치 생성
git checkout develop
git checkout -b feature/history-ui
git push -u origin feature/history-ui
```

**폴더 구조 생성:**
```bash
mkdir -p src/features/history
mkdir -p src/utils
```

**1단계: localStorage 유틸리티 작성**
```javascript
// src/utils/localStorage.js
const STORAGE_KEY = 'weather-menu-history'

export const loadHistoryFromStorage = () => {
  try {
    const serializedHistory = localStorage.getItem(STORAGE_KEY)
    return serializedHistory ? JSON.parse(serializedHistory) : []
  } catch (err) {
    console.error('Failed to load history from localStorage:', err)
    return []
  }
}

export const saveHistoryToStorage = (history) => {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(history))
  } catch (err) {
    console.error('Failed to save history to localStorage:', err)
  }
}
```

**2단계: historySlice 작성**
```javascript
// src/features/history/historySlice.js
import { createSlice } from '@reduxjs/toolkit'
import { loadHistoryFromStorage, saveHistoryToStorage } from '../../utils/localStorage'

const historySlice = createSlice({
  name: 'history',
  initialState: {
    recommendations: loadHistoryFromStorage()  // 페이지 로드 시 localStorage에서 불러오기
  },
  reducers: {
    addRecommendation: (state, action) => {
      state.recommendations.unshift(action.payload)  // 최신 항목을 맨 앞에 추가
      saveHistoryToStorage(state.recommendations)    // localStorage에 저장
    },
    removeRecommendation: (state, action) => {
      const index = action.payload
      state.recommendations.splice(index, 1)
      saveHistoryToStorage(state.recommendations)
    },
    clearAllHistory: (state) => {
      state.recommendations = []
      saveHistoryToStorage([])
    }
  }
})

export const { addRecommendation, removeRecommendation, clearAllHistory } = historySlice.actions
export default historySlice.reducer
```

---

## Git 협업 워크플로우

### 기본 작업 흐름

**1. 작업 시작 전 (매번 필수)**
```bash
# develop 브랜치로 이동
git checkout develop

# 최신 변경사항 받기
git pull origin develop

# 내 feature 브랜치로 이동
git checkout feature/내-브랜치명

# develop의 최신 내용을 내 브랜치에 적용
git merge develop
```

**2. 작업 중 커밋**
```bash
# 변경된 파일 확인
git status

# 변경사항 스테이징
git add .

# 의미있는 메시지로 커밋
git commit -m "feat: 날씨 선택 컴포넌트 기본 구조 추가"

# 원격 브랜치에 푸시
git push origin feature/내-브랜치명
```

**3. Pull Request 생성**
1. GitHub 웹사이트 접속
2. **Pull requests** → **New pull request**
3. **base**: `develop` ← **compare**: `feature/내-브랜치명`
4. 제목: `[DAY-N] 기능명 구현`
5. 설명에 완성된 기능과 확인사항 작성

### 커밋 메시지 규칙

```bash
# 새 기능 추가
git commit -m "feat: 날씨 선택 버튼 컴포넌트 추가"

# 버그 수정
git commit -m "fix: 메뉴 추천 랜덤 로직 오류 수정"

# 스타일 변경
git commit -m "style: 날씨 버튼 hover 효과 추가"

# 리팩토링
git commit -m "refactor: weatherSlice 액션명 변경"

# 설정 변경
git commit -m "config: Redux store에 새 slice 연결"
```

---

## 자주 묻는 질문

### Q1: Redux가 너무 어려워요. 더 쉬운 방법은 없나요?

**A:** Redux는 처음에는 복잡해 보이지만 패턴을 이해하면 단순합니다. 다음 순서로 학습하세요:

1. **useState 복습**: 컴포넌트 내부 상태 관리
2. **props 전달 문제 이해**: 여러 컴포넌트가 같은 데이터를 공유할 때의 어려움
3. **Redux의 필요성**: 전역 상태 관리의 장점
4. **작은 예제부터**: 팀원 A가 만든 예제부터 시작

### Q2: 에러가 발생했을 때 어떻게 해야 하나요?

**A:** 다음 순서로 확인하세요:

1. **콘솔 에러 메시지 확인**: 브라우저 개발자 도구 → Console 탭
2. **import/export 확인**: 파일 경로와 함수명이 정확한지 확인
3. **Redux DevTools 확인**: 크롬 확장프로그램 설치 후 상태 변화 확인
4. **팀원들에게 도움 요청**: 카카오톡이나 GitHub Issues 활용

### Q3: 다른 팀원의 코드와 충돌이 발생하면?

**A:** 충돌 해결 방법:

```bash
# 1. 충돌 파일 확인
git status

# 2. VS Code에서 충돌 파일 열기
# 충돌 부분에 <<<<<<< ======= >>>>>>> 표시가 나타남

# 3. 충돌 부분을 수동으로 수정
# 4. 수정 후 다시 커밋
git add .
git commit -m "resolve: develop 브랜치 충돌 해결"
```

### Q4: 컴포넌트에서 Redux 상태가 업데이트되지 않아요.

**A:** 체크리스트:

1. **useSelector가 올바른 경로를 참조하는지 확인**
   ```javascript
   // 올바른 예
   const weather = useSelector(state => state.weather.selectedWeather)
   
   // 잘못된 예
   const weather = useSelector(state => state.selectedWeather)
   ```

2. **dispatch가 올바르게 호출되는지 확인**
   ```javascript
   const dispatch = useDispatch()
   dispatch(setWeather('cold'))  // 액션 함수 호출 확인
   ```

3. **store에 slice가 연결되어 있는지 확인** (팀원 A가 담당)

### Q5: localStorage 데이터가 저장되지 않아요.

**A:** 확인사항:

1. **브라우저의 localStorage 지원 확인**: 개발자 도구 → Application → Local Storage
2. **데이터 형태 확인**: 객체는 JSON.stringify로 변환 후 저장
3. **에러 발생 여부**: try-catch 블록에서 에러 메시지 확인

### Q6: 팀원들과 진행 상황을 어떻게 공유하나요?

**A:** 소통 방법:

1. **일일 진행 상황**: 디스코드에 간단히 공유
   ```
   [Day-2 진행상황]
   - weatherSlice 기본 구조 완성
   - 내일: 날씨 선택 컴포넌트 작업 예정
   - 이슈: Redux 연결 부분에서 에러 발생 중
   ```

2. **기술적 질문**: GitHub Issues 활용
3. **코드 리뷰**: Pull Request 댓글 활용

---

## 개발 진행 체크리스트

### 개발 시작 전
- [ ] 리포지토리 클론 완료
- [ ] `npm install` 실행 완료
- [ ] `npm run dev` 정상 실행 확인
- [ ] 자신의 feature 브랜치 생성 완료

### 개발 중 (매일)
- [ ] develop 브랜치에서 최신 코드 pull
- [ ] 작업 후 의미있는 커밋 메시지로 커밋
- [ ] 원격 브랜치에 push
- [ ] 진행 상황 팀원들과 공유

### 기능 완성 후
- [ ] Pull Request 생성
- [ ] 팀원들에게 코드 리뷰 요청
- [ ] 피드백 반영 후 merge

**파이팅! 함께 좋은 프로젝트 만들어봅시다! 🚀**