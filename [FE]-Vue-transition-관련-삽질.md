> 작성 예정

((TL;DR: `v-show`를 `v-if`로 바꾸니 전환 효과가 예상한 모습은 아니더라도 그나마 자연스럽게 바뀜))

![v-show를 사용하였을 때 전환 효과](https://user-images.githubusercontent.com/82272900/188446368-e188c083-e417-4397-a468-4903471f93de.gif)  
*`v-show`를 사용하였을 때 전환 효과*

![v-if를 사용하였을 때 전환 효과](https://user-images.githubusercontent.com/82272900/188446873-ccd834ad-3b7a-4774-baad-7281aa00136f.gif)  
*`v-if`를 사용하였을 때 전환 효과*

![attribute modifications에서 break할 때의 디버거 화면](https://user-images.githubusercontent.com/82272900/188447391-6339cf30-04c7-45f0-b35b-b2da16c661d9.png)  
*뒤로 가기 버튼 element에 Break on attribute modifications를 설정하고, element의 위치가 이상하게 지정되는 시점의 디버거 화면*  

`./node_modules/@vue/runtime-dom/dist/runtime-dom.esm-bundler.js`의 `applyTransition()` 함수에서, `newPos`가 ~~(개발자 입장에서)~~ 의도하지 않은 x축, y축 값을 가지고 있음. 이로 인해 현재 위치와 새로 적용될 위치의 차이값인 `dx`, `dy`의 계산이 부정확해진 것.

CSS `box-sizing` 문제일수도 있지 않을까??