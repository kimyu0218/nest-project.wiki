## nestjs cli 설치
```bash
npm i -g @nestjs/cli
```

<br>

## nest 프로젝트 생성
```bash
nest new nest-project --strict
```

<br>

## 코드 포맷팅 설정
### eslint 설정 추가
```bash
# eslint-config-airbnb-typescript
npm install --save-dev eslint-config-airbnb-typescript @typescript-eslint/eslint-plugin@^6.0.0 @typescript-eslint/parser@^6.0.0
```

```js
// .eslintrc.js
...
  extends: [
    ...
    'airbnb',
    'airbnb-typescript',
  ],
...
```

### prettier 설정 추가
```bash
# @trivago/prettier-plugin-sort-imports
npm install --save-dev @trivago/prettier-plugin-sort-imports
```

```json
// .prettierrc
{
  "singleQuote": true,
  "trailingComma": "all",
  "plugins": ["@trivago/prettier-plugin-sort-imports"],
  "importOrder": ["^@core/(.*)$", "^@server/(.*)$", "^@ui/(.*)$", "^[./]"],
  "importOrderParserPlugins": ["typescript", "decorators-legacy"],
  "importOrderSeparation": false,
  "importOrderSortSpecifiers": true
}
```