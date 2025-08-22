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
2. **팀원 A, B**: store 설정 완료 후 병렬 작업 (2-4일차)
3. **팀원 C**: 다른 팀원들 완료 후 통합 작업 (5일차)
4. **전체 팀**: 추가 기능 구현 (5-6일차)

### 커밋 메시지 규칙

```bash
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 포매팅, 세미콜론 누락 등
refactor: 코드 리팩토링
test: 테스트 코드
chore: 빌드 업무, 패키지 매니저 설정 등
```

### 추가 기능 브랜치 전략

**5일차 이후 추가 기능 개발:**
```bash
# 제외 음식 기능
git checkout -b feature/exclude-foods
git push -u origin feature/exclude-foods

# 즐겨찾기 기능  
git checkout -b feature/favorites
git push -u origin feature/favorites
```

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
2. useSelector 경로가 올바른지 확인 (`state.weather.selected`)
3. dispatch로 액션을 올바르게 호출했는지 확인
4. Redux DevTools로 액션 실행 여부 확인

### Q3: 타입별 폴더 구조에서 import 경로가 헷갈려요.

**A:** import 패턴을 정리해보세요:
```javascript
// selector 폴더의 컴포넌트에서
import { action } from '../slice/sliceName'     // slice 폴더로
import data from '../data/fileName.json'       // data 폴더로

// store.js에서
import reducer from '../features/slice/sliceName'  // features를 거쳐서
```

### Q4: 날씨와 온도 조합 로직이 복잡해요.

**A:** 단계별로 차근차근 생각해보세요:

**🤔 생각해볼 질문들:**
- 아무것도 선택하지 않은 경우는 어떻게 처리할까요?
- 날씨만 선택했을 때는? 온도만 선택했을 때는?
- 둘 다 선택했을 때 조합 메뉴가 없다면 어떻게 할까요?
- 제외 음식 필터링은 어느 단계에서 적용할까요?

**💡 힌트:**
- `if-else` 문으로 경우의 수를 나눠보세요
- 조합 키를 만들 때 문자열 합치기를 활용해보세요
- fallback(대안) 로직을 생각해보세요
- 제외 음식 필터링은 마지막 단계에서!

### Q5: localStorage는 어떻게 사용하나요?

**A:** 브라우저 저장소 사용 패턴을 학습해보세요:

**🤔 생각해볼 질문들:**
- 문자열만 저장할 수 있다면 객체는 어떻게 저장할까요?
- 저장된 데이터가 없으면 어떻게 될까요?
- 에러가 발생할 수 있는 상황들은 무엇일까요?

**💡 힌트:**
- `JSON.stringify()`와 `JSON.parse()` 검색해보세요
- `try-catch` 문으로 안전하게 처리해보세요
- 기본값을 설정하는 방법을 생각해보세요

**localStorage 유틸리티 예시:**
```javascript
// utils/localStorage.js
export const saveToLocalStorage = (key, data) => {
  try {
    localStorage.setItem(key, JSON.stringify(data))
  } catch (error) {
    console.error('Failed to save to localStorage:', error)
  }
}

export const loadFromLocalStorage = (key, defaultValue = []) => {
  try {
    const item = localStorage.getItem(key)
    return item ? JSON.parse(item) : defaultValue
  } catch (error) {
    console.error('Failed to load from localStorage:', error)
    return defaultValue
  }
}
```

### Q6: 이미지는 어떻게 import 하나요?

**A:** Vite에서 이미지 사용 방법을 알아보세요:

**🤔 생각해볼 질문들:**
- 정적 파일과 동적 import의 차이점은?
- 조건에 따라 다른 이미지를 보여주려면?

**💡 힌트:**
- `import` 문으로 이미지를 가져와보세요
- 객체나 함수를 활용해서 조건부 이미지 선택해보세요
- Vite 공식 문서의 "Static Assets" 섹션을 찾아보세요

### Q7: 제외 음식 필터링이 작동하지 않아요.

**A:** 제외 음식 로직을 체크해보세요:

**🤔 확인해볼 포인트들:**
- menuSlice에서 excludedFoods 상태를 올바르게 받아오고 있나요?
- 메뉴 이름과 제외 음식 이름이 정확히 일치하나요?
- 필터링 로직이 올바른 순서로 실행되고 있나요?

**💡 디버깅 팁:**
```javascript
// MenuRecommender.jsx에서
const excludedFoods = useSelector(state => state.exclude.excludedFoods)
console.log('제외 음식 목록:', excludedFoods)

// 메뉴 추천 전에 로그 확인
const handleRecommend = () => {
  console.log('추천 시 제외 음식:', excludedFoods)
  dispatch(recommendMenu({ excludedFoods }))
}
```

### Q8: 즐겨찾기 토글이 제대로 동작하지 않아요.

**A:** 즐겨찾기 로직을 점검해보세요:

**🤔 확인해볼 포인트들:**
- 메뉴 객체의 고유성을 어떻게 판단하고 있나요?
- 중복 체크 로직이 올바르게 작동하나요?
- localStorage 저장/불러오기가 정상 작동하나요?

**💡 힌트:**
```javascript
// favoritesSlice.js에서 중복 체크
const isAlreadyFavorite = state.items.some(item => 
  item.menu.name === action.payload.name
)

if (isAlreadyFavorite) {
  // 제거 로직
  state.items = state.items.filter(item => 
    item.menu.name !== action.payload.name
  )
} else {
  // 추가 로직
  state.items.push({
    id: Date.now().toString(),
    menu: action.payload,
    addedAt: Date.now()
  })
}
```

### Q9: 여러 slice의 상태를 한 번에 사용하는 방법은?

**A:** 컴포넌트에서 여러 useSelector를 사용하세요:

```javascript
// MenuRecommender.jsx에서
import { useSelector, useDispatch } from 'react-redux'

function MenuRecommender() {
  const selectedWeather = useSelector(state => state.weather.selected)
  const selectedTemperature = useSelector(state => state.temperature.selected)
  const excludedFoods = useSelector(state => state.exclude.excludedFoods)
  const currentMenu = useSelector(state => state.menu.currentRecommendation)
  const favorites = useSelector(state => state.favorites.items)
  
  const dispatch = useDispatch()
  
  const handleRecommend = () => {
    dispatch(recommendMenu({
      weather: selectedWeather,
      temperature: selectedTemperature,
      excludedFoods: excludedFoods
    }))
  }
  
  return (
    // JSX
  )
}
```

### Q10: Redux DevTools가 보이지 않아요.

**A:** Redux DevTools 설정을 확인하세요:

1. **브라우저 확장 프로그램 설치**
   - Chrome: Redux DevTools Extension 설치
   - Firefox: Redux DevTools 설치

2. **store.js 설정 확인**
   ```javascript
   import { configureStore } from '@reduxjs/toolkit'
   
   const store = configureStore({
     reducer: {
       // reducers
     },
     // Redux DevTools는 configureStore에서 자동으로 활성화됨
   })
   ```

3. **개발자 도구에서 Redux 탭 확인**
   - F12 → Redux 탭 클릭
   - 액션 실행 시 상태 변화 모니터링

---

## 개발 진행 체크리스트

### 환경 설정 (이미 완료됨)
- ✅ 리포지토리 클론
- ✅ `npm install` (모든 패키지 자동 설치)
- ✅ Tailwind CSS 설정 완료
- ✅ Redux Toolkit 기본 구조 완료
- ✅ 타입별 폴더 구조 완료
- ✅ JSON 데이터 형식 확정

### 1-4일차: 기본 기능 개발
- [ ] **팀원 C**: Redux store 설정 완료
- [ ] **팀원 A**: weatherSlice + WeatherSelector 완료
- [ ] **팀원 B**: temperatureSlice + menuSlice 완료
- [ ] **팀원 C**: historySlice + HistoryList 완료
- [ ] **전체**: 기본 기능 통합 테스트

### 5일차: 제외 음식 기능
- [ ] excludeSlice 작성 완료
- [ ] ExcludeManager 컴포넌트 완료
- [ ] menuSlice에 필터링 로직 추가
- [ ] localStorage 연동 테스트
- [ ] 제외 음식 기능 전체 테스트

### 6일차: 즐겨찾기 기능
- [ ] favoritesSlice 작성 완료
- [ ] FavoritesList 컴포넌트 완료
- [ ] 메뉴 추천 결과에 즐겨찾기 토글 버튼 추가
- [ ] 즐겨찾기에서 랜덤 추천 기능
- [ ] localStorage 연동 테스트

### 7일차: 최종 완성
- [ ] 전체 기능 통합 테스트
- [ ] UI/UX 개선 및 스타일링 완성
- [ ] 버그 수정 및 성능 최적화
- [ ] README 및 문서 최종 업데이트

### 개발 중 (매일)
- [ ] develop 브랜치에서 최신 코드 pull
- [ ] 작업 후 의미있는 커밋
- [ ] Redux DevTools로 상태 변화 확인
- [ ] 진행 상황 팀원들과 공유

### 기능 완성 후
- [ ] 자신의 slice와 컴포넌트 연동 테스트
- [ ] 다른 팀원 slice와의 조합 테스트
- [ ] Pull Request 생성
- [ ] 팀원들 코드 리뷰
- [ ] 피드백 반영 후 merge

### 통합 테스트 (5일차)
- [ ] 날씨 선택 → 배경 변화 확인
- [ ] 온도 선택 → 상태 업데이트 확인
- [ ] 조합 선택 → 메뉴 추천 로직 확인
- [ ] 히스토리 저장 → localStorage 동기화 확인
- [ ] 제외 음식 → 필터링 로직 확인
- [ ] 즐겨찾기 → 토글 및 추천 기능 확인
- [ ] 전체 플로우 → 사용자 시나리오 테스트

---

## 🎯 최종 목표 달성 지표

### **기술적 성과**
- **Redux 패턴 완전 습득**: 6개 slice를 통한 다양한 상태 관리 경험
- **실전 협업 능력**: Git Flow를 통한 팀 개발 프로세스 완성
- **사용자 중심 사고**: localStorage를 활용한 개인화 기능 구현

### **포트폴리오 완성도**
- **기본 기능**: 날씨/온도별 메뉴 추천 시스템
- **고급 기능**: 제외 음식 관리, 즐겨찾기 시스템
- **기술적 깊이**: Redux + localStorage 동기화 패턴

### **학습 검증 방법**
1. **Redux DevTools**로 모든 액션과 상태 변화 추적 가능
2. **코드 리뷰**를 통한 팀원 간 지식 공유
3. **사용자 시나리오** 테스트로 실제 앱 수준 완성도 확인

**성공적인 Redux 학습 프로젝트를 만들어봅시다!** 🚀

---

## 📚 추가 학습 자료

### Redux 공식 문서
- [[Redux Toolkit 공식 가이드](https://redux-toolkit.js.org/)](https://redux-toolkit.js.org/)
- [[Redux 패턴과 모범 사례](https://redux.js.org/style-guide/style-guide)](https://redux.js.org/style-guide/style-guide)

### 참고할 만한 패턴들
- **Local State vs Global State**: 언제 Redux를 사용해야 할까?
- **Slice 설계 원칙**: 하나의 slice는 하나의 관심사만
- **비동기 처리**: createAsyncThunk vs 컴포넌트에서 처리
- **성능 최적화**: useSelector 최적화, React.memo 활용

**이 프로젝트를 통해 Redux의 모든 것을 경험해보세요!** ✨