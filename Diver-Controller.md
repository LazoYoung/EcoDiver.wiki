## 스크립트 기능
- 수중 물리엔진을 구현
- 세부적인 튜닝 가능
- 수영하는 자세 2가지
  - 양팔을 앞뒤로 움직이면 앞으로 전진
  - 한손을 옆으로 움직이면 제자리 회전

파일 위치: `Assets/Script/Interaction`/`DiverController.cs`

## 초기 세팅
1. 새로운 Scene을 추가하면 [[XR Origin]]과 함께 해당 스크립트를 추가해야 한다.
2. Hierarchy 창에서 XR Origin 개체를 선택한다. 없으면 [직접 추가한다.](https://github.com/LazoYoung/EcoDiver/wiki/XR-Origin)
3. 오른쪽 Inspector 창에서 Add Component > Scripts > `DiverController` 스크립트를 추가한다.
4. 스크립트가 동작하려면 Input, Forward Reference 설정이 필요하다.

## 스크립트 튜닝
![image](https://github.com/LazoYoung/EcoDiver/assets/9482578/c91fddbe-7014-42e9-973b-31a73447f978)

~~사실 마우스를 올려보면 도움말을 볼 수 있지만 익명의 요청으로 다시 정리하였다~~ 

### Components
- Input: (필수) XR 컨트롤러 입력 소스. `InputController` 스크립트를 선택하자
- Forward device: (필수) 플레이어의 정면을 알려주는 소스. `Main Camera`를 선택하자

### Controls
- Trigger Mode: 체크 해제하면 트리거 버튼을 누르지 않아도 수영모션을 인식한다
- Left Button: 왼손 트리거 버튼 매핑
- Right Button: 오른손 트리거 버튼 매핑

### Physics
- Swim Force: 정면으로 수영할 때 플레이어가 받는 추진력 (기본: 3 N)
- Spin Torque: 제자리에서 회전할 때 받는 돌림힘 (기본: 0.01 J/rad)
- Drag Force: 유체 저항력, 값이 커지면 더 빨리 정지한다 (기본: 0.3 N)
- Sink Speed: 중력과 부력의 합으로 서서히 가라앉는 속도 (기본: 1 m/s)
- Min Input: 컨트롤러 속도 최소임계값, 잘못된 입력을 무시한다 (기본 0.5 m/s)
- Cooldown: 컨트롤러 입력 쿨타임 (기본 0.3 s)

### Experiment
- Verbose: 디버깅 메시지 출력
- Force Underwater: 물 밖에서도 수영할 수 있도록 처리


## 스크립트 한계
- XR Device Simulator 호환 X
  - 요청한다면 구현해볼 수 있음