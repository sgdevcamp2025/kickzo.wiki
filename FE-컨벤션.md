# Git & GitHub

## 🤔 Issue

---

1. **이슈 제목 형식**

이슈 제목은 대괄호 `[ ]`안에 **FE, BE, iOS, INFRA, COMMON** 를 적고, 내용을 적도록 합니다.

- `FE`: 프론트엔드 관련 이슈
- `BE`: 백엔드 관련 이슈
- `iOS`: 모바일 관련 이슈
- `INFRA`: 인프라 관련 이슈
- `COMMON`: 공통 이슈/그 외에 기타 이슈

***Example***

- `[FE] FEAT: 메인 페이지 UI 추가`
- `[BE] BUG:방 상태관리 트랜잭션 무결성 문제`
- `[iOS] FIX: concurrency를 이용한 API 로직 수정`
- `[INFRA] FIX: Kong Gateway yml 파일 수정`
- `[COMMON] FIX: 토큰, 인증 관련 로직 수정`
1. **이슈 작성 규칙**
- 태스크를 가능한 한 세분화하여 생성합니다.
- 하나의 이슈에는 가능한 5개의 커밋 내외로 작업하도록 합니다.
- 이슈 내용은 템플릿을 사용합니다.

## 🌳 Branch

---

브랜치명 작성 기준은 아래 형식을 따르도록 합니다.

**`구분/기준브랜치/작업_키워드/#이슈번호`**

- **구분**
    - **fe**: 프론트엔드 관련 브랜치
    - **be**: 백엔드 관련 브랜[]치
    - **common**: 공통 작업/기타 작업 관련 브랜치
- **기준 브랜치**
    - 새로운 브랜치를 생성할 때 기준이 되는 브랜치(main, dev)
- **작업_키워드**
    - **작업**: 기능 추가, 버그 수정 등의 키워드를 작성합니다.
    - **키워드**: 해당 작업에 대한 간단한 키워드를 작성합니다.
    - `feat_login`
- **#이슈번호**
- 관련 이슈에 대한 이슈번호를 #뒤에 적도록 합니다.

***Example***

- `fe/dev/feat_api/#138`
- `common/dev/feat_login/#138`

## **:outbox_tray: Commit**

---

커밋 메시지를 작성할 때는 대괄호 안에 `[FE/BE/COMMON]`중 하나를 입력합니다.

이후 `KEYWORD: 내용 설명 #이슈번호`를 적습니다.

- 예시:
    - `FEAT`: 새로운 기능 추가 및 개선
    - `FIX`: 기존 기능 수정 (주로 안 좋았던 것에서 좋은 것으로)
    - `BUG`: 버그 수정
    - `REFACTOR`: 결과의 변경 없이 코드의 구조를 재조정한 경우
    - `TEST`: 테스트 코드 추가
    - `DOCS`: 코드가 아닌 문서를 수정한 경우
    - `DELETE`: 파일을 삭제하는 작업만 수행
    - `MOVE`: 파일 또는 폴더명을 수정하거나 위치(경로)를 변경
    - `ETC`: 그 외 기타 수정

***Example***

- `[COMMON] BUG: 로그인 시 쿠키 누락 버그 수정 #138`
- `[FE] FEAT: 회원가입 폼 추가 #42`
- `[COMMON] DOCS: readme에 AWS 관련 내용 추가 #4242`

## 🔃 Pull Request

PR 제목은 대괄호 `[ ]`안은 **[FE/BE/COMMON]** 중 하나를 입력합니다.

커밋과 동일한 제목 룰을 적용합니다.

PR 내용은 템플릿을 이용해주세요!

***Example***

- `[FE] FEAT: 회원가입 폼 추가 #42`
- `[BE] BUG: 로그인 시 쿠키 누락 버그 수정 #138`

# FE

---

### 일반

- `eslint`는 `@typescript-eslint` 플러그인을 사용합니다.

***example*** `.eslintrc`

```
// .eslintrc
module.exports = {
  parser: "@typescript-eslint/parser",
  parserOptions: {
    ecmaFeatures: {
      jsx: true,
    },
    ecmaVersion: 13,
    sourceType: "module",
  },
  plugins: ["react", "@typescript-eslint"],
  extends: [
    "eslint:recommended",
    "plugin:react/recommended",
    "airbnb",
    "plugin:@typescript-eslint/recommended",
    "plugin:prettier/recommended",
    "plugin:storybook/recommended",
  ],
  env: {
    browser: true,
    es2021: true,
  },
  rules: {
    "@typescript-eslint/interface-name-prefix": 0,
    "@typescript-eslint/explicit-function-return-type": 1,
    "@typescript-eslint/explicit-module-boundary-types": 0,
    "@typescript-eslint/no-explicit-any": 1,
    "react/button-has-type": 0,
    "react/jsx-filename-extension": 0,
    "no-shadow": 0,
    "import/no-extraneous-dependencies": 0,
    "react/function-component-definition": 0,
    "no-useless-catch": 0,
    "max-classes-per-file": 0,
    "react/react-in-jsx-scope": "off",
    "react/no-array-index-key": 0,
    "no-param-reassign": 0,
    "@typescript-eslint/no-empty-function": 0,
    camelcase: 0,
        "no-use-before-define": "off",
    "import/extensions": [
      "off",
      "always",
      {
        js: "never",
        jsx: "never",
        ts: "never",
        tsx: "never",
      },
    ],
  },
  settings: {
    "import/resolver": {
      node: {
        extensions: [".ts", ".tsx", ".js", ".jsx"],
      },
    },
  },
};
```

- `prettier`로 '텍스트'를 일관되게 저장합니다.

***example***

```
.prettierrc
```

```
// .prettierrc
{
  "singleQuote": false,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "printWidth": 80,
    "bracketSpacing": true,
  "arrowParens": "always"
}
```

- `IF ELSE` 대신 빠른 `RETURN`의 코딩 스타일을 지향합니다.

### 폴더 이름

- 복수형으로 작성합니다.

```
pages/
    - MainPage.tsx
    - LoginPage.tsx
```

### 파일 이름

- **컴포넌트 파일**
    - `PascalCase` 방식으로 작성합니다.
    - `두 단어` 이상의 조합으로 작성합니다.
        - 일반적으로 폴더 명의 단수 형을 끝에 추가하여 파일 명을 조합합니다.
    - ***example***

```
LoginPage.vue
HomeButton.vue
```

- **일반 파일**
    - `camelCase` 방식으로 작성합니다.
    - 한 단어인 경우 `소문자`로 작성합니다.
    - ***example***

```
cookies.ts
```

### 변수 명, 함수 명

- `camelCase`로 작성합니다.
- 변수명은 명사로 작성합니다.
- 함수명은 동사로 시작하도록 작성합니다.

### 함수 작성 방법

- `arrow function`으로 작성합니다.

### import

- 절대 경로를 사용합니다.
    - @ → src 폴더를 의미합니다.
- ***example***

```
import MenuBar from "@/components/common/MenuBar.vue";
```

- `vite.config.ts`에서 `src/` 폴더를 `@`로 별칭으로 만들어 사용합니다.
- ***example***

```
vite.config.ts
```

```
export default defineConfig({
  plugins: [vue(), vueJsx()],
  resolve: {
    alias: {
      "@": fileURLToPath(new URL("./src", import.meta.url)),
    },
  },
});
```

### Interface

- `PascalCase`로 작성합니다.

### 이미지 파일

- 가능한 `.svg` 파일을 사용합니다.
- vue 파일로 만들어 import해 사용합니다.

```
<template>
  <svg>...</svg>
</template>
```

## 색상

- `.css` 에 정의된 변수를 사용합니다.

```
:root {
  --ui_brand_uc_100: #fc6020;
  --ui_brand_uc_200: #fff9e9;
  --ui_w_uc_100: #fff;
  --ui_w_uc_200: hsla(0,0%,100%,0.5);
}
```