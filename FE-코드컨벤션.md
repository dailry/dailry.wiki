## 디렉토리 구조
- `src` 하위에 `components`, `pages`, `constants` 등을 나눠서 만든다.
- 컴포넌트는 `src/components` 하위에 해당 컴포넌트명으로 된 폴더를 만든다.
- 폴더 안에는 컴포넌트, 스타일, 스토리북 파일을 모두 가지고 있어야 한다.
ex) `src/components/Button`
```
Button.jsx
Button.styled.jsx
Button.stories.js
```
## 명명규칙
[변수명에 자주 사용되는 단어](https://github.com/puranium235/puranium235/wiki/%EB%B3%80%EC%88%98%EB%AA%85%EC%97%90-%EC%9E%90%EC%A3%BC-%EC%82%AC%EC%9A%A9%EB%90%98%EB%8A%94-%EB%8B%A8%EC%96%B4)
### 상수
- 상수는 대문자 `SNAKE_CASE`로 작성한다.
- 똑같은 자리에 사용할 수 있는 상수의 경우 모아서 상수 객체로 작성한다.
- 상수 객체의 경우 객체명은 `SNAKE_CASE`로, `key`는 `camelCase`로 작성한다.
```JavaScript
const LIMIT = 3
const MAPPING = {
  key: 'value',
};
```
### 변수
- 변수는 `camelCase`로 작성한다.
- `const`를 지향하고, `var`는 절대 사용하지 않는다.
- `boolean` 타입의 변수는 `is/has/can` 접두사를 붙인다.
- 배열은 복수형으로 사용한다.
- 정규표현식은 `r`로 시작한다.
```JavaScript
const isLoggedIn = true;
const numbers = [];
const rName = /.*/;
```
### 함수
- 함수는 `camelCase`로 작성한다.
- `boolean` 타입을 반환하는 함수는 `is/has/can` 접두사를 붙인다.
- API를 호출하는 함수는 `get/post/patch/del`중 해당하는 접두사를 붙인다.
### Event Handler
- 컴포넌트의 `prop`으로 넘기는 이벤트 핸들러는 `on` 접두사를 붙인다.
- 이벤트를 직접 처리하는 함수는 `handle + 명사 + 동사` 형태로 작명한다.
```JavaScript
<MyComponent onNameChange={handleNameChange} />
```
### styled-component 태그
- 전체 영역: `Container`
- 영역의 묶음: `{Name}Area`
- 의미없는 태그: `<>`
```html
<Container>
  <ContentsArea>
    <Contents>...</Contents>
    <Contents>...</Contents>
  </ContentsArea>
</Container>
```
### 폴더
- 기본 : `camelCase`
- 컴포넌트 : `PascalCase`
### 파일
- 컴포넌트의 경우 `.jsx`
- 그 외에 `.js`
- customHook의 경우 `use+함수명`
## import/export
### 모듈
- 컴포넌트의 경우에는 `export default`를 수행한다.
- 이외에는 선언과 동시에 `export`한다.
```JavaScript
const Component = () => {};
export defult Component;

export const a = () => {}
```
### 정적 파일
- `svg` 파일은 `index.js`에서 `ReactComponent`로 한번에 내보낸다.
```JavaScript
// index.js
export { ReactComponent as KBCardLogo } from './kb.svg';

// import
import { KBCardLogo } from '../../assets/svg';
```
- `.jpg`, `.png`와 같은 일반이미지는 src 링크를 import해 사용한다.
```JavaScript
import baemin from '../../../assets/image/baemin.png';
```
## React/JSX style
### 컴포넌트 선언
- 컴포넌트는 화살표 함수로 선언한다.
```JavaScript
const Component = () => {};
export default Component;
```
### 컴포넌트 props
- 컴포넌트 내부에서 구조분해할당 한다.
```JavaScript
const Component = (props) => {
  const { 
          title,
          text,
          ...rest 
         } = props;
```
### 스타일 파일
- 모든 css는 style 파일에 선언한다.
- 사용자 정의 컴포넌트의 경우 `styled component`로, 기존 컴포넌트의 경우 `css prop`으로 사용한다.
```JavaScript
import * as S from './Component.styled'
```
### css props
- `css prop`은 스타일 파일에 따로 정의하여 import해 사용한다.
- `css prop`은 스타일 파일의 가장 하단에 위치한다.
```JavaScript
<AddButton css={S.addButton} />
```
## CSS
### 크기 단위
- %, px만 사용한다.
- 크기가 0인 경우 단위를 붙이지 않는다.
### 속성 선언 순서 [참고](https://uxkm.io/publishing/css/03-cssMiddleclass/10-css_attr_rule#gsc.tab=0)
- 아래 자료를 참고해 속성을 작성하고, 그룹 별로 개행을 추가한다.
```
1. display - 표시(관련속성:visibility)
2. overflow - 넘침
3. flex - 흐름(관련속성:clear)
4. position - 위치(관련속성:top,right,bottom,left,z-index)

5. width & height - 크기
6. margin & padding(그룹) - 간격

7. border(그룹) - 테두리
8. background(그룹) - 배경

9. font(그룹) - 폰트(관련속성:colr,letter-spacing,text-align,text-decoration,text-indent,vertical-align,white-space 등)

10. animation - 동작(관련속성:animation,transform,transition,marquee 등)

11. 기타 - 위에 언급되지 않은 나머지 속성들로 폰트의 관련 속성 이후에 선언하며, 기타 속성 내의 선언 순서는 무관함.
```
## 기타 코드 스타일
### 함수
- 함수는 함수 표현식을 사용하며, 화살표 함수를 사용한다.
- 한줄로 작성하는 경우 return을 명시하지 않는다.
- 매개변수가 하나인 경우에도 괄호를 사용한다.
```JavaScript
// bad
function fnName() {};
[1,2,3].map(function(x){
    retrun {};
})

// good
const fnName = () => {};
[1,2,3].map((x) => x);
```
### 블록 구문
- 한 줄짜리 블록일 경우라도 {}를 생략하지 않고, 명확히 줄 바꿈 하여 사용한다
```JavaScript
// bad
if(true) return 'hello'

// good
if(true){
  return 'hello'
}
```
### ESLint, Prettier
- Airbnb 규칙을 기본으로 한다.
- `.eslintrc`와 `.prettierrc` 파일을 참고한다.