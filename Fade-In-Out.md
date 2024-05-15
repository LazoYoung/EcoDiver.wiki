씬 전환간 페이드 인/아웃을 적용할 수 있다.
## 사용법
- `Fade Screen`의 `FadeIn()` 혹은 `FadeOut()`을 호출해서 페이드 인/아웃을 실행할 수 있다.
- `SceneManager`에 `Fade Screen`을 집어넣으면 페이드 인/아웃이 자동 적용된다.

## 기본 구성
### XR Physics
`Fade Screen`
- 위치: XR Physics - XR Origin - Camera Offset - Main Camera - Fade Screen
- 목적: 사용자 눈을 가리는 용도.

### Game Systems
`SceneManager`
- 위치: Scene - SceneManagaer
- 목적: 씬 이동

## 인스펙터 구성
### Fade Screen 
카메라 앞에 검은 칸막이를 두고, alpha 값을 변경해 선명도를 조절하여 페이드 인/아웃을 구현한다.

- `Fade On Start`: 화면을 켤 때 Fade In / Out 여부를 알려준다.
- `Fade Duration`: 몇 초동안 페이드 아웃(아웃만 된다. 일단은?..)을 적용할 것인지 설정한다.

참고: [Smooth Scene Fade Transition in VR - YouTube](https://www.youtube.com/watch?v=JCyJ26cIM0Y)

기본적으로 disable 상태로하여 개발 간 시야를 가리는 불편함을 없앴다. (Scene Manager가 이를 enable 한다.)


### Scene Manager
씬 이동을 담당한다.

- (임시, 테스트용도) `Load Button`: 버튼을 눌렀을 때 씬을 이동한다. 
- `Fade Screen`: 씬을 이동할 때 페이드 아웃을 할 스크린을 선택한다. 위 경로 참고.

시나리오라는 SceneDetail들의 배열을 유지하며, 현재 씬을 자체적으로 검색하고 다음 씬을 선택한다. (프로덕션 시나리오, 테스트 시나리오가 있다.)