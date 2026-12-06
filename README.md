# unity_practice_05

**Unity 키 입력 처리**를 연습한 저장소입니다. (2023-04)

## 📝 연습 내용

`Update()`에서 `Input` 클래스로 키 입력 상태를 구분해 로그를 출력합니다.

| 입력 | 동작 |
|:--|:--|
| `Input.anyKeyDown` | 아무 키나 누르면 "플레이어가 아무 키를 눌렀습니다." |
| `Input.GetButtonDown("Jump")` | 누른 순간 "점프!" |
| `Input.GetButton("Jump")` | 누르고 있는 동안 "점프 모으는 중..." |
| `Input.GetButtonUp("Jump")` | 뗀 순간 "슈퍼 점프!!" |

커밋 `unity_practice_05` → `06-1` → `06-2` → `06-3` 순서로 실습을 이어서 진행했습니다.

## 🛠 환경

- Unity 2021.3.21f1
- C#

## 📂 위치

- 스크립트: `Assets/NewBehaviourScript.cs`
- 씬: `Assets/Scenes/SampleScene.unity`
