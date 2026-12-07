# UE5 C++ TPS Zombie Shooter
 
언리얼 엔진 5.7과 C++로 만든 3인칭 슈팅 프로토타입입니다.
캐릭터, 무기, 발사체, 데미지, 애니메이션 연동을 C++ 클래스로 직접 구현하고, 좀비 AI를 붙여 테스트했습니다. (2025.11.25 ~ 2025.11.27)
 
<!-- 플레이 영상이나 GIF를 여기에 넣기 -->
 
## 개요
 
| 항목 | 내용 |
| --- | --- |
| 엔진 | Unreal Engine 5.7 |
| 언어 | C++, Blueprint |
| 장르 | 3인칭 슈팅 (TPS) |
| 인원 | 1인 |
 
## 구현 내용
 
### 캐릭터 (`ABaseCharacter`)
- SpringArm과 Camera를 붙인 3인칭 캐릭터, 카메라 방향 기준 이동
- 무기는 `ChildActorComponent`로 들고, 주운 무기 클래스로 바꿔 끼우는 방식
- Enhanced Input으로 발사(누를 때 시작, 뗄 때 정지), 재장전, 조준 바인딩
- 무기 상태(`Unarmed`, `Pistol`, `Rifle`)에 따라 애니메이션 전환
- 피격 시 랜덤 섹션의 피격 몽타주, 사망 시 사망 몽타주 후 래그돌
 
### 무기와 발사체 (`AWeaponBase`, `AProjectileBase`)
- **화면 중앙 조준**: 화면 중앙을 월드로 디프로젝트해서 라인 트레이스하고, 총구 소켓에서 맞은 지점을 향해 발사
- 약간의 탄 퍼짐과 반동(카메라 피치)
- **연사**: `bFullAuto` 무기는 타이머로 `RefireRate`마다 다시 발사, 단발 무기는 마지막 발사 시간으로 연사 속도 제한
- 탄약 수, 재장전 몽타주, 총구 화염, 발사음
- 발사체는 `ProjectileMovementComponent`로 날아가고, 맞으면 `ApplyPointDamage`와 탄흔 데칼
- 권총, 자동 권총, 소총, 유탄 발사기를 블루프린트로 파생
 
### 데미지 처리
- `TakeDamage`를 override해서 데미지 이벤트 종류(`FPointDamageEvent`, `FRadialDamageEvent`)를 구분
- 포인트 데미지는 맞은 위치에 피 이펙트
 
### 애니메이션 (`UBaseAnimInstance`)
- `NativeUpdateAnimation`에서 속도, 이동 방향, 조준 Yaw/Pitch, 앉기, 공중 상태를 C++로 계산
- 좌우 기울이기(Lean) 각도를 `FInterpTo`로 부드럽게 보간
- 커스텀 애님 노티파이: 재장전 타이밍에 탄약 채우기(`AnimNotify_Reload`), 발소리, 사망 후 처리
- 권총·소총 앉기 애니메이션
 
### 카메라 (`ABasePCM`)
- PlayerCameraManager를 상속해 조준할 때 FOV를 줄이는 줌 구현, `FInterpTo`로 보간
 
### 아이템 (`APickupItemBase`)
- 닿으면 종류(`Use`, `Eat`, `Equip`)에 따라 처리, 장착 아이템은 무기 교체
- 무한 아이템 옵션(`bIsInfinity`)
 
### 좀비
- `AZombie`: 체력과 데미지 처리, 상태(`Normal`, `Chase`, `Battle`, `Death`)
- `UZombieAnimInstance`: 속도와 상태를 애니메이션에 전달
- AI Controller에 AI Perception을 붙이고, Behavior Tree로 플레이어를 찾아 이동
- 플레이어에게 다가가면 공격해서 데미지를 줌
 
## 코드 구조
 
```
Source/Project57
├── Base        # 캐릭터, AnimInstance, GameMode, PlayerController, CameraManager, HUD, 아이템
├── Weapon      # WeaponBase, ProjectileBase, DamageType
├── Zombie      # Zombie, AI Controller, AnimInstance
└── AnimNotify  # Reload, StepSound, DeadEnd, NotifyState
```
 
## 실행 방법
 
1. 언리얼 엔진 5.7과 Visual Studio 2022(C++ 게임 개발 워크로드) 설치
2. `Project57.uproject` 오른쪽 클릭 → **Generate Visual Studio project files**
3. `Project57.uproject` 실행 (처음 실행할 때 C++ 모듈을 빌드함)
4. 기본 맵 `Content/MyProject/Maps/TestMap`에서 플레이
 
## 사용한 에셋
 
- 캐릭터, 무기, 애니메이션: Unreal Engine 5.7 템플릿 (Third Person, First Person, Combat)
- 좀비: Fab
 
