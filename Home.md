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
│   ├── App.jsx                    # 메인 애플리케이션 (시안 기반 HTML 구조 완성)
│   ├── main.jsx                   # 애플리케이션 진입점
│   ├── index.css                  # Tailwind CSS 설정 완료
│   ├── app/
│   │   └── store.js               # Redux store 기본 구조
│   ├── features/                  # 기능별 폴더 (기본 틀 완성)
│   │   ├── weather/               # 팀원 A 담당
│   │   │   ├── weatherSlice.js    # 기본 틀만 있음
│   │   │   ├── WeatherSelector.jsx # 기본 틀만 있음
│   │   │   └── index.js
│   │   ├── temperature/           # 팀원 B 담당
│   │   │   ├── temperatureSlice.js # 기본 틀만 있음
│   │   │   ├── TemperatureSelector.jsx # 기본 틀만 있음
│   │   │   └── index.js
│   │   ├── menu/                  # 팀원 B 담당
│   │   │   ├── menuSlice.js       # 기본 틀만 있음
│   │   │   ├── MenuRecommender.jsx # 기본 틀만 있음
│   │   │   └── index.js
│   │   └── history/               # 팀원 C 담당
│   │       ├── historySlice.js    # 기본 틀만 있음
│   │       ├── HistoryList.jsx    # 기본 틀만 있음
│   │       └── index.js
│   └── utils/                     # 팀원 C가 생성할 예정
│       └── localStorage.js        # localStorage 헬퍼
├── public/                        # 정적 파일들
├── postcss.config.js              # PostCSS 설정 (Tailwind 포함)
├── tailwind.config.js             # Tailwind 설정 (프로젝트 색상 테마 포함)
├── package.json                   # 모든 의존성 설치 완료
└── README.md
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
- 날씨 선택 버튼에서 선택한 값 → 메뉴 추천 컴포넌트에서 사용
- 온도 선택 버튼에서 선택한 값 → 메뉴 추천 로직에서 조합 사용
- 추천받은 메뉴 → 히스토리에 저장

### 기본 구조 이해하기

```javascript
// 예시: weatherSlice.js
import { createSlice } from '@reduxjs/toolkit'

const weatherSlice = createSlice({
  name: 'weather',                    
  initialState: {                     
    selected: null                    // null, 'blur', 'sun', 'rain'
  },
  reducers: {                         
    setWeather: (state, action) => {
      state.selected = action.payload
    },
    clearWeather: (state) => {
      state.selected = null
    }
  }
})

export const { setWeather, clearWeather } = weatherSlice.actions
export default weatherSlice.reducer
```

### 컴포넌트에서 Redux 사용하기

```javascript
// WeatherSelector.jsx 예시
import { useSelector, useDispatch } from 'react-redux'
import { setWeather } from './weatherSlice'

function WeatherSelector() {
  const selectedWeather = useSelector(state => state.weather.selected)
  const dispatch = useDispatch()

  const handleWeatherClick = (weather) => {
    dispatch(setWeather(weather))
  }

  return (
    <div className="flex justify-center space-x-4">
      <button 
        onClick={() => handleWeatherClick('blur')}
        className={`px-4 py-2 rounded-full ${
          selectedWeather === 'blur' ? 'bg-gray-500' : 'bg-gray-300'
        }`}
      >
        흐린날
      </button>
      {/* 다른 버튼들... */}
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
   - initialState에 필요한 속성들 정의 (선택된 날씨를 저장할 곳)
   - 날씨 값: null(초기값), 'blur'(흐린날), 'sun'(햇빛쨍쨍), 'rain'(비오는날)
   - 필요한 액션들: 날씨 선택, 선택 초기화
   - 다른 slice 파일들 참고해서 패턴 학습

2. **WeatherSelector 컴포넌트 완성**
   - 3개 버튼 UI 구현 (App.jsx의 기존 구조 참고)
   - useSelector로 Redux 상태 읽기
   - useDispatch로 액션 실행
   - 선택된 버튼과 선택되지 않은 버튼 스타일 구분
   - Tailwind CSS 클래스 활용

3. **날씨별 배경 변경 로직**
   - App.jsx에서 useSelector로 현재 선택된 날씨 가져오기
   - 날씨별로 다른 배경 스타일 적용 (조건부 클래스명)
   - tailwind.config.js에 정의된 날씨 색상 활용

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
   - 날씨+온도 조합별 메뉴 데이터 객체 생성
   - 구조: 날씨(blur/sun/rain) → 온도(cold/hot) → 메뉴 배열
   - 각 메뉴 객체에 food와 image 속성 포함
   - export를 사용해서 다른 파일에서 import 가능하게 설정

2. **temperatureSlice 완성**
   - 기본 틀 파일의 TODO 부분 완성
   - 온도 선택 상태 관리 (null, 'cold', 'hot')
   - 필요한 액션들 정의
   - weatherSlice 구조 참고해서 비슷하게 작성

3. **menuSlice 완성**
   - 현재 추천된 메뉴 정보 저장
   - 추천 액션: 날씨+온도 조합을 받아서 해당하는 메뉴에서 랜덤 선택
   - 특별한 경우 처리:
     - 아무것도 선택하지 않은 경우: 전체 메뉴에서 랜덤
     - 날씨만 선택: 해당 날씨의 모든 온도 메뉴에서 랜덤
     - 온도만 선택: 모든 날씨의 해당 온도 메뉴에서 랜덤
   - Math.random() 활용한 랜덤 로직 구현

4. **컴포넌트 완성**
   - TemperatureSelector: 추운날/더운날 선택 버튼
   - MenuRecommender: 추천 버튼과 결과 표시
   - useSelector로 다른 slice 상태도 읽어오기 (날씨 상태 등)
   - Redux 액션 실행하는 이벤트 핸들러 작성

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
   - 현재 빈 reducer 객체에 모든 slice들 연결
   - 다른 팀원들이 작성한 slice 파일들을 import
   - configureStore의 reducer 속성에 각 slice 추가
   - 적절한 키 이름 사용 (weather, temperature, menu, history)

2. **localStorage 유틸리티** (`src/utils/localStorage.js` 새로 생성)
   - localStorage에서 데이터 읽어오는 함수
   - localStorage에 데이터 저장하는 함수
   - JSON 변환 처리 (stringify/parse)
   - 에러 처리 (try-catch 사용)
   - 키 이름 정의: 'weather-menu-history'

3. **historySlice 완성**
   - 기본 틀 파일의 TODO 부분 완성
   - localStorage에서 초기 데이터 로드하는 initialState
   - 필요한 액션들: 기록 추가, 개별 삭제, 전체 삭제
   - 각 액션 실행 시 localStorage에도 동시 저장
   - 추천 기록 데이터 구조 설계 (메뉴명, 추천시간, 조건 등)

4. **HistoryList 컴포넌트 완성**
   - Redux 상태에서 히스토리 데이터 읽어오기
   - 기록 목록을 화면에 표시
   - 각 기록마다 삭제 버튼 구현
   - 전체 삭제 버튼 구현
   - useDispatch로 삭제 액션 실행

5. **App.jsx 통합 작업**
   - main.jsx에 Redux Provider 설정 추가
   - 기존 HTML 구조를 실제 컴포넌트로 교체
   - 각 컴포넌트들의 import 경로 설정
   - 전체 레이아웃 및 반응형 디자인 완성
   - 메뉴 추천 완료 시 히스토리에 자동 추가되도록 연동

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
1. `src/index.css`에 Tailwind 지시문이 있는지 확인:
   ```css
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   ```
2. App.jsx에서 `import './index.css'` 했는지 확인
3. 개발 서버 재시작: `npm run dev`

### Q2: Redux 상태가 업데이트되지 않아요.

**A:** 체크리스트:
1. store.js에 해당 slice가 연결되어 있는지 확인
2. useSelector 경로 확인: `state.weather.selected` (올바른 경로)
3. dispatch로 액션 호출: `dispatch(setWeather('blur'))`
4. Redux DevTools로 액션 실행 여부 확인

### Q3: 다른 팀원 코드와 충돌이 발생하면?

**A:** 
```bash
git status  # 충돌 파일 확인
# VS Code에서 충돌 부분 수정 (<<<<<<< ======= >>>>>>> 표시)
git add .
git commit -m "resolve: develop 브랜치 충돌 해결"
```

### Q4: 메뉴 데이터 구조를 어떻게 사용하나요?

**A:** 팀원 B가 제안한 구조를 사용하세요:
```javascript
// 날씨+온도 조합으로 접근
const menus = menuData[weather][temperature]; // 예: menuData['blur']['cold']

// 전체 메뉴 접근 (아무것도 선택하지 않은 경우)
const allMenus = Object.values(menuData)
  .flatMap(weatherData => Object.values(weatherData))
  .flat();
```

### Q5: localStorage 데이터가 저장되지 않아요.

**A:** 
1. 브라우저 개발자 도구 → Application → Local Storage 확인
2. JSON.stringify/parse 사용 여부 확인
3. try-catch로 에러 처리 확인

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