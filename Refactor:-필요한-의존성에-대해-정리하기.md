## 필요한 의존성 추리기
### 기존에 사용중이던 의존성들
```json
"dependencies": {
    "@emotion/react": "^11.7.1",
    "@emotion/styled": "^11.6.0",
    "@mui/material": "^5.4.2",
    "@reduxjs/toolkit": "^1.7.1",
    "@types/react-redux": "^7.1.22",
    "@types/styled-components": "^5.1.25",
    "axios": "^0.24.0",
    "http-proxy-middleware": "^2.0.3",
    "react": "^17.0.2",
    "react-dom": "^17.0.2",
    "react-redux": "^7.2.6",
    "react-router": "^6.2.2",
    "react-router-dom": "^6.2.2",
    "redux": "^4.1.2",
    "redux-devtools-extension": "^2.13.9",
    "redux-logger": "^3.0.6",
    "redux-saga": "^1.1.3",
    "redux-thunk": "^2.4.1",
    "styled-components": "^5.3.5",
    "swiper": "^8.1.0",
    "typesafe-actions": "^5.1.0",
    "typescript": "^4.6.2"
  },
  "devDependencies": {
    "@babel/core": "^7.16.7",
    "@babel/preset-env": "^7.16.8",
    "@babel/preset-react": "^7.16.7",
    "@types/axios": "^0.14.0",
    "@types/react-dom": "^17.0.11",
    "@types/redux-logger": "^3.0.9",
    "babel-loader": "^8.2.3",
    "clean-webpack-plugin": "^4.0.0",
    "css-loader": "^6.5.1",
    "file-loader": "^6.2.0",
    "html-webpack-plugin": "^5.5.0",
    "image-webpack-loader": "^8.1.0",
    "img-loader": "^4.0.0",
    "mini-css-extract-plugin": "^2.5.3",
    "style-loader": "^3.3.1",
    "ts-loader": "^9.2.6",
    "typescript-plugin-css-modules": "^3.4.0",
    "url-loader": "^4.1.1",
    "webpack": "^5.66.0",
    "webpack-cli": "^4.9.1",
    "webpack-dev-server": "^4.7.3"
  }
```
### 문제점
1. style 관련 의존성이 지나치게 많음   
=> 그렇다면 어떤 라이브러리를 사용할 것인가?   
  class를 통해 스타일을 변화시키는것은 react의 안티패턴 중 하나. 즉, 가급적이면 지양하는 방향으로 가야함   
  하지만 이번 프로젝트에서 스타일을 변화시킬 필요가 있으므로, props를 통한 스타일 변화가 가능한 styled-component와 emotion의 두 가지 선택지가 존재   
  styled-component가 emotion보다 무겁다고는 하나, 아주 근소한 차이일 뿐이고, SSR이 아닌 CSR을 사용할 것이기 때문에 ServerStyleSheet를 설정할 필요도 없다.   
  위와 같은 이유에서 프로젝트의 전반적인 스타일링은 styled-component를 사용하기로 했다.   

   => MUI를 써야 하는가?   
  처음에는 Grid 시스템을 사용할 목적으로 사용했었으나, styled-component만 사용해도 Grid 시스템은 충분히 구현 가능함   
  기존에 구현되어있는 여러 가지 UI들을 가져다가 사용할 수 있는 것은 장점이 맞으나 이 또한 직접 구현해두면 그만이다.   
  고로, MUI 또한 필요가 없으므로 의존성 목록에서 제거한다.   
      
2. 