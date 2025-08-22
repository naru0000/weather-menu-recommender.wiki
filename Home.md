# Weather Menu Recommender - 작업 가이드

## 목차
1. [[프로젝트 시작하기](#프로젝트-시작하기)]
2. [[프로젝트 구조 이해하기](#프로젝트-구조-이해하기)]
3. [[Redux Toolkit 기초](#redux-toolkit-기초)]
4. [[팀원별 작업 가이드](#팀원별-작업-가이드)]
5. [[추가 기능 구현 가이드](#추가-기능-구현-가이드)]
6. [[Git 협업 워크플로우](#git-협업-워크플로우)]
7. [[자주 묻는 질문](#자주-묻는-질문)]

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

### 최종 확정된 구조 (타입별 폴더)

```
weather-menu-recommender/
├── src/
│   ├── App.jsx                    # 메인 애플리케이션
│   ├── main.jsx                   # 애플리케이션 진입점
│   ├── index.css                  # Tailwind CSS 설정
│   ├── app/
│   │   └── store.js               # Redux store 설정
│   ├── features/                  # 기능별 폴더
│   │   ├── slice/                 # Redux 로직만 모음
│   │   │   ├── weatherSlice.js    # 날씨 선택 상태 (팀원 A)
│   │   │   ├── temperatureSlice.js # 온도 선택 상태 (팀원 B)
│   │   │   ├── menuSlice.js       # 메뉴 추천 로직 (팀원 B)
│   │   │   ├── historySlice.js    # 히스토리 관리 (팀원 C)
│   │   │   ├── excludeSlice.js    # 제외 음식 관리 (추가 기능)
│   │   │   └── favoritesSlice.js  # 즐겨찾기 관리 (추가 기능)
│   │   ├── selector/              # UI 컴포넌트만 모음
│   │   │   ├── WeatherSelector.jsx # 날씨 선택 UI (팀원 A)
│   │   │   ├── TemperatureSelector.jsx # 온도 선택 UI (팀원 B)
│   │   │   ├── MenuRecommender.jsx # 메뉴 추천 UI (팀원 B)
│   │   │   ├── HistoryList.jsx    # 히스토리 UI (팀원 C)
│   │   │   ├── ExcludeManager.jsx # 제외 음식 관리 UI (추가)
│   │   │   └── FavoritesList.jsx  # 즐겨찾기 UI (추가)
│   │   └── data/                  # 정적 데이터
│   │       └── menuData.json      # 메뉴 데이터 (JSON)
│   ├── assets/                    # 정적 자원
│   │   └── images/                # 이미지 파일들
│   │       ├── backgrounds/       # 배경 이미지
│   │       └── foods/             # 음식 이미지
│   └── utils/                     
│       └── localStorage.js        # localStorage 헬퍼 (팀원 C)
├── public/                        # 정적 파일들
├── postcss.config.js              # PostCSS 설정 (Tailwind 포함)
├── tailwind.config.js             # Tailwind 설정 (프로젝트 색상 테마 포함)
├── package.json                   # 모든 의존성 설치 완료
└── README.md
```

### 📁 타입별 폴더 구조의 import 패턴

**기본 import 규칙:**
- **slice 폴더**: Redux 로직만 포함
- **selector 폴더**: UI 컴포넌트만 포함  
- **data 폴더**: JSON 형태의 정적 데이터

**주요 import 예시:**
```javascript
// WeatherSelector.jsx에서
import { setWeather, clearWeather } from '../slice/weatherSlice'

// MenuRecommender.jsx에서 (여러 slice 조합)
import { selectWeather } from '../slice/weatherSlice'
import { selectTemperature } from '../slice/temperatureSlice'
import { selectExcludedFoods } from '../slice/excludeSlice'
import { recommendMenu } from '../slice/menuSlice'
import menuData from '../data/menuData.json'

// store.js에서 (모든 slice 연결)
import weatherReducer from '../features/slice/weatherSlice'
import temperatureReducer from '../features/slice/temperatureSlice'
import menuReducer from '../features/slice/menuSlice'
import historyReducer from '../features/slice/historySlice'
import excludeReducer from '../features/slice/excludeSlice'
import favoritesReducer from '../features/slice/favoritesSlice'
```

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
- 날씨 선택 (흐린날/비오는날/햇빛쨍쨍한날) → 메뉴 추천에서 사용
- 온도 선택 (추운날/더운날) → 메뉴 추천에서 사용
- 날씨+온도 조합 → 최적화된 메뉴 추천
- 추천받은 메뉴 → 히스토리에 저장
- 제외 음식 목록 → 모든 추천에서 필터링
- 즐겨찾기 목록 → 특별 추천 모드

### 확정된 상태 구조

```javascript
// 전체 Redux 상태 구조
{
  weather: {
    selected: null | 'cloudy' | 'rainy' | 'sunny'
  },
  temperature: {
    selected: null | 'cold' | 'hot'
  },
  menu: {
    currentRecommendation: null | object
  },
  history: {
    recommendations: array
  },
  exclude: {
    excludedFoods: array
  },
  favorites: {
    items: array
  }
}
```

### 기본 slice 작성 패턴

**생각해보세요:**
- slice의 `name`은 무엇으로 할까요?
- `initialState`에는 어떤 데이터가 필요할까요? 
- 사용자가 할 수 있는 **행동(액션)**들은 무엇일까요?

**힌트:**
```javascript
import { createSlice } from '@reduxjs/toolkit'

const weatherSlice = createSlice({
  name: '???',  // 이 slice의 이름은?
  initialState: {
    // TODO: 선택된 날씨를 저장할 변수가 필요해요
  },
  reducers: {
    // TODO: 날씨를 설정하는 함수를 만들어보세요
    // TODO: 선택을 초기화하는 함수도 필요할까요?
  }
})

// export는 어떻게 해야 할까요?
```

### 컴포넌트에서 Redux 사용하기

**생각해보세요:**
- Redux 상태를 읽으려면 어떤 hook을 써야 할까요?
- Redux 상태를 변경하려면 어떤 hook을 써야 할까요?
- 버튼 클릭 이벤트와 Redux 액션을 어떻게 연결할까요?

**힌트:**
```javascript
import { useSelector, useDispatch } from 'react-redux'
// TODO: 필요한 액션들을 import 해보세요

function WeatherSelector() {
  // TODO: Redux에서 현재 선택된 날씨를 가져오세요
  // TODO: 액션을 실행할 수 있는 dispatch 함수를 가져오세요

  const handleClick = (weatherType) => {
    // TODO: 버튼 클릭 시 Redux 상태를 업데이트하세요
  }

  return (
    // TODO: 3개의 버튼을 만들고 onClick 이벤트를 연결하세요
    // 힌트: 선택된 버튼은 다른 스타일을 적용해보세요
  )
}
```

---

## 팀원별 작업 가이드

### 팀원 A: 날씨 선택 기능

**담당 브랜치:** `feature/weather-setup`

**담당 기능:**
- weatherSlice 완성 (`features/slice/weatherSlice.js`)
- WeatherSelector 컴포넌트 완성 (`features/selector/WeatherSelector.jsx`)
- 날씨별 배경 변경 로직 (App.jsx에 적용)

**작업 순서:**

```bash
# 1. feature 브랜치 생성
git checkout develop
git checkout -b feature/weather-setup
git push -u origin feature/weather-setup
```

**주요 작업:**

1. **weatherSlice 완성** (`src/features/slice/weatherSlice.js`)

   **🤔 생각해보세요:**
   - 날씨 선택 상태를 어떻게 저장할까요? (null, 'cloudy', 'rainy', 'sunny')
   - 사용자가 할 수 있는 행동은? (날씨 선택하기, 선택 초기화하기)
   
   **💡 힌트:**
   - `createSlice`의 `initialState`에는 무엇이 들어가야 할까요?
   - `reducers`에는 어떤 함수들이 필요할까요?
   - `export`는 어떻게 해야 다른 파일에서 사용할 수 있을까요?

2. **WeatherSelector 컴포넌트 완성** (`src/features/selector/WeatherSelector.jsx`)

   **🤔 생각해보세요:**
   - Redux 상태를 읽으려면 어떤 hook을 써야 할까요?
   - 버튼 클릭 시 Redux 상태를 어떻게 업데이트할까요?
   - 선택된 버튼과 선택되지 않은 버튼을 어떻게 구분할까요?
   
   **💡 힌트:**
   - `useSelector`로 현재 상태를 가져와보세요
   - `useDispatch`로 액션을 실행해보세요
   - 조건부 스타일링을 활용해보세요

3. **날씨별 배경 변경 로직** (App.jsx에 적용)

   **🤔 생각해보세요:**
   - App.jsx에서 날씨 상태를 어떻게 알 수 있을까요?
   - 조건에 따라 다른 배경을 어떻게 적용할까요?
   
   **💡 힌트:**
   - App.jsx에서도 `useSelector`를 사용할 수 있어요
   - 삼항 연산자나 객체를 활용해보세요
   - `assets/images/backgrounds/` 폴더의 이미지를 import 해보세요

**학습 포인트:**
- createSlice의 구조와 사용법
- useSelector와 useDispatch 사용법
- Redux DevTools로 상태 변화 확인하기
- 조건부 스타일링 및 이미지 import

### 팀원 B: 온도 선택 + 메뉴 추천 기능

**담당 브랜치:** `feature/temperature-menu`

**담당 기능:**
- temperatureSlice, menuSlice 완성
- TemperatureSelector, MenuRecommender 컴포넌트 완성
- menuData.json 구성 및 날씨+온도 조합별 추천 로직

**작업 순서:**

```bash
# 1. feature 브랜치 생성
git checkout develop
git checkout -b feature/temperature-menu
git push -u origin feature/temperature-menu
```

**주요 작업:**

1. **메뉴 데이터 구성** (`src/features/data/menuData.json`)

   **🤔 생각해보세요:**
   - 날씨별, 온도별, 조합별 메뉴를 어떻게 구분해서 저장할까요?
   - 각 메뉴에는 어떤 정보가 필요할까요? (이름, 설명, 이미지?)
   
   **💡 힌트:**
   - JSON 객체의 구조를 설계해보세요
   - `weather`, `temperature`, `combination` 같은 카테고리로 나눠보세요
   - 나중에 랜덤 선택하기 쉬운 구조인지 생각해보세요

2. **temperatureSlice 완성** (`src/features/slice/temperatureSlice.js`)

   **🤔 생각해보세요:**
   - weatherSlice와 비슷한 구조가 될까요?
   - 온도는 몇 개의 선택지가 있나요? ('cold', 'hot')
   
   **💡 힌트:**
   - weatherSlice를 참고해서 비슷한 패턴으로 만들어보세요
   - 액션과 selector의 이름을 적절히 바꿔보세요

3. **menuSlice 완성** (`src/features/slice/menuSlice.js`)

   **🤔 생각해보세요:**
   - 현재 추천된 메뉴를 어떻게 저장할까요?
   - 랜덤 추천 로직은 어디에 구현해야 할까요?
   - 날씨와 온도 상태를 어떻게 가져와서 사용할까요?
   - **제외 음식 필터링**은 어떻게 적용할까요?
   
   **💡 힌트:**
   - 다른 slice의 상태도 참조할 수 있어요
   - `Math.random()`과 배열의 `length`를 활용해보세요
   - 여러 조건문으로 단계별로 처리해보세요
   - 제외 음식 목록을 받아서 `filter()` 메서드 활용해보세요

4. **컴포넌트 완성**

   **🤔 생각해보세요:**
   - TemperatureSelector는 WeatherSelector와 어떻게 다를까요?
   - MenuRecommender에서는 어떤 상태들을 읽어와야 할까요?
   - "오늘 뭐 먹지?" 버튼을 클릭하면 어떤 일이 일어나야 할까요?
   - 제외 음식 상태도 함께 고려해야 할까요?
   
   **💡 힌트:**
   - 기존 컴포넌트 패턴을 재사용해보세요
   - 여러 slice의 상태를 동시에 사용해보세요
   - 추천 결과를 예쁘게 표시해보세요

**학습 포인트:**
- 여러 slice 간의 데이터 조합 활용
- JSON 데이터 import 및 활용
- 복잡한 조건부 로직 구현
- Math.random()을 활용한 랜덤 선택
- 배열 필터링을 통한 조건부 데이터 처리

### 팀원 C: 히스토리 관리 + 통합 + 추가 기능

**담당 브랜치:** `feature/history-integration`

**담당 기능:**
- historySlice, excludeSlice, favoritesSlice 완성 및 Redux store 설정
- HistoryList, ExcludeManager, FavoritesList 컴포넌트
- localStorage 연동, 전체 App.jsx 통합 및 스타일링

**작업 순서:**

```bash
# 1. feature 브랜치 생성
git checkout develop
git checkout -b feature/history-integration
git push -u origin feature/history-integration
```

**주요 작업:**

1. **Redux store 설정 완성** (`src/app/store.js`)

   **🤔 생각해보세요:**
   - 모든 slice를 어떻게 하나의 store에 연결할까요?
   - 각 slice에는 어떤 이름을 붙여야 할까요?
   - 총 6개의 slice(weather, temperature, menu, history, exclude, favorites)를 연결해야 해요
   
   **💡 힌트:**
   - `configureStore`를 사용해보세요
   - `reducer` 객체에 각 slice를 연결해보세요
   - import 경로를 확인해보세요

2. **localStorage 유틸리티** (`src/utils/localStorage.js`)

   **🤔 생각해보세요:**
   - 데이터를 브라우저에 저장하고 불러오려면 어떻게 해야 할까요?
   - JSON 형태로 저장하려면 어떤 변환이 필요할까요?
   - 에러가 발생하면 어떻게 처리해야 할까요?
   
   **💡 힌트:**
   - `localStorage.setItem()`과 `localStorage.getItem()` 사용
   - `JSON.stringify()`와 `JSON.parse()` 활용
   - `try-catch`로 에러 처리

3. **historySlice 완성** (`src/features/slice/historySlice.js`)

   **🤔 생각해보세요:**
   - 히스토리는 배열 형태로 저장할까요?
   - 새 기록을 추가할 때는 어디에 추가해야 할까요? (앞? 뒤?)
   - 특정 기록을 삭제하려면 어떤 정보가 필요할까요?
   
   **💡 힌트:**
   - 초기 상태를 localStorage에서 불러와보세요
   - 배열 메서드들을 활용해보세요 (unshift, filter 등)
   - 각 액션 후에 localStorage에 저장해보세요

4. **excludeSlice 완성** (`src/features/slice/excludeSlice.js`)

   **🤔 생각해보세요:**
   - 제외 음식 목록은 어떤 형태로 저장할까요?
   - 음식 이름만 저장할까요, 아니면 더 많은 정보가 필요할까요?
   - 중복 추가를 어떻게 방지할까요?
   
   **💡 힌트:**
   - 각 제외 음식에 고유 ID를 부여해보세요
   - 추가 시간(timestamp) 정보도 함께 저장해보세요
   - 중복 체크 로직을 추가해보세요

5. **favoritesSlice 완성** (`src/features/slice/favoritesSlice.js`)

   **🤔 생각해보세요:**
   - 즐겨찾기 항목에는 어떤 정보가 들어가야 할까요?
   - 이미 즐겨찾기에 있는 메뉴를 다시 추가하려면?
   - 즐겨찾기에서 랜덤 추천하는 로직은 어디에?
   
   **💡 힌트:**
   - 메뉴 객체 전체를 저장해보세요
   - 중복 체크 로직을 구현해보세요
   - 랜덤 선택 함수를 slice 내에 만들어보세요

6. **컴포넌트 작성**

   **🤔 생각해보세요:**
   - HistoryList: 히스토리 배열을 어떻게 화면에 표시할까요?
   - ExcludeManager: 입력 필드와 목록을 어떻게 구성할까요?
   - FavoritesList: 즐겨찾기 아이템들을 어떻게 예쁘게 표시할까요?
   
   **💡 힌트:**
   - 각 컴포넌트마다 해당하는 slice의 상태와 액션을 연결
   - 입력 폼은 useState와 함께 활용
   - 조건부 렌더링으로 빈 목록 처리

7. **App.jsx 통합 작업**

   **🤔 생각해보세요:**
   - 모든 컴포넌트를 어떻게 하나의 화면에 배치할까요?
   - 메뉴 추천이 완료되면 자동으로 히스토리에 추가되려면?
   - Redux Provider는 어디에 설정해야 할까요?
   
   **💡 힌트:**
   - `main.jsx`에서 Provider 설정
   - 컴포넌트들을 import 해서 배치
   - useEffect나 액션 내부에서 히스토리 추가 로직 구현

**학습 포인트:**
- Redux store의 전체 구조 이해
- localStorage와 Redux 상태 동기화
- 여러 컴포넌트를 하나의 앱으로 통합
- 자동 상태 업데이트 로직 구현
- 복잡한 상태 관리와 사용자 입력 처리

**중요한 작업 순서:**
1. 먼저 store 설정을 완료해야 다른 팀원들이 Redux 테스트 가능
2. 다른 팀원들의 slice 작업 완료 후 통합 작업 진행
3. 메뉴 추천과 히스토리 연동은 마지막에 구현
4. 추가 기능(exclude, favorites)은 기본 기능 완성 후 진행

---

## 추가 기능 구현 가이드

### 5일차: 제외 음식 기능 구현

**구현 목표:**
- 사용자가 원하지 않는 음식을 제외 목록에 추가
- 메뉴 추천 시 제외된 음식은 자동으로 필터링
- localStorage로 제외 목록 영구 저장

**핵심 로직 힌트:**

```javascript
// excludeSlice.js 핵심 로직
const excludeSlice = createSlice({
  name: 'exclude',
  initialState: {
    excludedFoods: [] // { id, name, addedAt } 형태의 배열
  },
  reducers: {
    addExcludeFood: (state, action) => {
      // TODO: 중복 체크 후 추가
      // TODO: localStorage 저장
    },
    removeExcludeFood: (state, action) => {
      // TODO: ID로 제거
      // TODO: localStorage 업데이트
    }
  }
})
```

**메뉴 추천 로직 수정:**

```javascript
// menuSlice에서 제외 음식 필터링 적용
const recommendMenu = (state, action) => {
  const { excludedFoods } = action.payload
  
  // 1. 기본 조건에 따른 메뉴 풀 선택
  let availableMenus = getMenusByCondition(weather, temperature)
  
  // 2. 제외 음식 필터링
  const excludedNames = excludedFoods.map(item => item.name)
  availableMenus = availableMenus.filter(menu => 
    !excludedNames.includes(menu.name)
  )
  
  // 3. 랜덤 선택
  // ...
}
```

### 6일차: 즐겨찾기 기능 구현

**구현 목표:**
- 추천받은 메뉴를 즐겨찾기에 추가/제거
- 즐겨찾기 목록 관리 (보기, 삭제)
- 즐겨찾기에서만 랜덤 추천하는 모드

**핵심 로직 힌트:**

```javascript
// favoritesSlice.js 핵심 로직
const favoritesSlice = createSlice({
  name: 'favorites',
  initialState: {
    items: [] // { id, menu, addedAt } 형태의 배열
  },
  reducers: {
    toggleFavorite: (state, action) => {
      // TODO: 이미 있으면 제거, 없으면 추가
    },
    recommendFromFavorites: (state) => {
      // TODO: 즐겨찾기에서 랜덤 선택
    }
  }
})
```

**컴포넌트 연동:**

```javascript
// MenuRecommender.jsx에서 즐겨찾기 토글 버튼 추가
const isFavorite = favorites.items.some(item => 
  item.menu.name === currentMenu.name
)

<button onClick={() => dispatch(toggleFavorite(currentMenu))}>
  {isFavorite ? '❤️ 즐겨찾기 해제' : '🤍 즐겨찾기 추가'}
</button>
```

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

1. **팀원 C**: Redux store 기본 설정 먼저 완료 (1일차)
2. **팀원 A, B**: store 설정 완