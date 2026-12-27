# ModelFixer

Tripo 등에서 만든 3D 모델(FBX)의 벌어진 틈과 빠진 면을 찾아 보여 주고, 고른 곳만 고쳐 주는 Windows 프로그램입니다.
AI를 쓰지 않고 정해진 규칙으로 검사하고 고칩니다.

![모델을 열면 찾은 문제를 색으로 표시합니다](images/screen.png)

## 왜 만들었나요

Tripo로 모델을 뽑다 보면 다 좋은데 꼭 어딘가 틈이 벌어지거나 면이 하나씩 빠져 있습니다. 잘 나올 때까지 계속 다시 뽑자니 비용이 아깝고, 그렇다고 매번 AI에게 고쳐 달라고 하자니 토큰이 아까웠습니다.

그래서 직접 만들었습니다. 다시 뽑지 않고, 토큰도 쓰지 않고, 내 PC에서 몇 번 클릭해 고치면 됩니다.

다만 아직 개발 초기라 모든 문제를 완벽하게 해결하지는 못합니다. 부족한 부분은 점차 개선할 예정입니다.

## 내려받기

1. [최신 버전](https://github.com/smileJiro/ModelFixer-Release/releases/latest)에서 `ModelFixer-….zip`을 받습니다.
2. 압축을 **모두 풉니다**.
3. `ModelFixer` 폴더 안의 `modelfixer.exe`를 실행합니다. 설치할 것은 없습니다.

- `modelfixer.exe`만 따로 옮기면 실행되지 않습니다. 폴더 안의 파일을 함께 두세요.
- 서명이 없는 프로그램이라 처음 실행할 때 "Windows의 PC 보호" 창이 나올 수 있습니다. 이 저장소에서 받은 파일이 맞으면 **추가 정보 → 실행**을 누르세요.

**필요한 환경:** Windows 10 또는 11 (64비트), OpenGL 3.3을 지원하는 그래픽 카드

## 사용 방법

1. **모델 열기**를 누르거나 FBX 파일을 창에 끌어다 놓습니다. 바로 검사가 시작됩니다.
2. 왼쪽 목록에서 문제를 누르면 그 자리로 이동합니다. 모델 위의 표시에 커서를 올리면 무엇이 문제인지 나옵니다.
3. 하나씩 보며 고치려면 목록 아래의 **이 항목만 수정**을 누르고, **다음**으로 넘어갑니다.
4. 여러 곳을 한 번에 고치려면 목록에서 **선택**을 누르거나 **모두 선택**을 누른 뒤, 오른쪽의 **수정**을 누릅니다. 고른 곳만 고칩니다.
5. 결과가 마음에 들지 않으면 **되돌리기**를 누릅니다.
6. **저장**을 누릅니다. `원래이름_fixed.fbx`라는 새 파일을 제안하며, 원본 파일에는 저장할 수 없습니다.

소매나 목처럼 **원래 열려 있어야 하는 곳**도 "빠진 면 / 개구부"로 표시됩니다. 의도한 모양인지는 프로그램이 정하지 않으므로 직접 확인하고, 그대로 둘 곳은 **그대로 두기**를 누르세요. 이 표시는 파일을 다시 열면 사라집니다.

텍스처는 저장한 FBX 안에 포함됩니다. 텍스처를 찾지 못했다고 나오면 이미지 파일을 모델 옆에 두고 다시 저장하세요. 저장이 끝날 때까지 원본 파일을 옮기거나 바꾸지 마세요.

## 조작

| 조작 | 동작 |
|---|---|
| 클릭 | 선택 / 해제 |
| 왼쪽 끌기 | 회전 |
| 오른쪽 끌기 | 이동 |
| 휠 | 확대 / 축소 |
| 위, 아래 화살표 | 이전, 다음 항목 |
| 스페이스 | 보고 있는 항목 선택 / 해제 |
| F | 보고 있는 항목으로 이동 |
| 목록에서 Shift+클릭 | 여기까지 선택 |
| 목록에서 Ctrl+클릭 | 이동하지 않고 선택만 |
| Ctrl+O / Ctrl+S | 열기 / 저장 |
| Ctrl+Z / Ctrl+Y | 되돌리기 / 다시 하기 |

표시가 겹쳐 보기 어려우면 왼쪽 목록에서 문제 종류 앞의 **체크박스**를 끄세요. 그 종류의 색 표시만 숨기고, 선택과 수정에는 영향이 없습니다.

문제가 모델 안쪽에 있어 보이지 않으면 **가려진 문제도 표시**나 **가리는 면 뚫어 보기**를 켜세요.

## 찾아내는 문제

| 종류 | 내용 | 고치는 방법 | "모두 선택"에 포함 |
|---|---|---|---|
| 갈라진 틈 | 한 점이어야 할 곳이 둘로 갈라져 벌어짐 | 두 점을 합쳐 닫음 | 예 |
| 면 방향 충돌 | 이웃한 면과 앞뒤가 반대 | 면을 뒤집어 주변과 맞춤 | 예 |
| 매달려 접힌 면 | 변 하나로만 붙어 뒤로 접힌 불필요한 면 | 면을 지움 | 예 |
| 노멀 오류 | 빛을 계산하는 방향이 면과 반대라 어두워 보임 | 방향을 다시 계산 | 예 |
| 빠진 면 / 개구부 | 면이 없어 열려 있음 | 테두리의 점끼리 이어 채움 | 직접 골라야 함 |
| 길쭉한 폴리곤 | 폭이 매우 좁아 음영이 깨질 수 있는 면 | 나누는 선을 바꾸거나 가까운 두 점을 합침 | 직접 골라야 함 |
| 비정상 연결 | 한 변에 면이 세 개 이상 붙음 | 작은 조각이나 잘못 걸린 가는 면을 떼어 냄 | 직접 골라야 함 |
| 닫히지 않는 열린 선 | 열린 선이 고리를 이루지 않음 | 자동 수정 없음 | 아니요 |

비정상 연결은 **모두 선택**으로 먼저 고친 다음에 골라야 잘 고쳐집니다.

고치면 다른 문제가 생기는 곳은 고치지 않고 남겨 둡니다. **고치지 못한 항목 보기**에서 이유를 볼 수 있습니다.

## 수정 전후

프로그램의 검사와 수정 기능으로 실제 메시를 고치며 찍었습니다. 색은 프로그램이 문제를 표시하는 색이고, 갈색은 뚫린 곳으로 보이는 면의 안쪽입니다. "예시용"이라고 적힌 그림은 이 모델에 알맞은 예가 없어 결함을 일부러 넣은 뒤 고친 것입니다.

### 빠진 면 채우기

새 점을 만들지 않고 테두리의 점끼리 이어 채웁니다. 초록색이 새로 생긴 면입니다.

![구멍이 면으로 채워지는 과정](images/filling.gif)

![구멍을 채우는 단계](images/filling-steps.png)

모델에 원래 있던 손목의 구멍입니다.

![빠진 면 수정 전후](images/opening.png)

### 갈라진 틈

벌어진 두 점을 합쳐 틈을 닫습니다.

![갈라진 틈 수정 전후](images/crack.png)

### 면 방향 충돌

뒤집힌 면을 주변과 같은 방향으로 돌립니다.

![면 방향 충돌 수정 전후](images/winding.png)

### 매달려 접힌 면

표면 안쪽에 접혀 있는 불필요한 면을 지웁니다. 가리는 면을 뚫고 본 모습입니다.

![매달려 접힌 면 수정 전후](images/fold.png)

### 노멀 오류

빛을 계산하는 방향을 바로잡아 음영이 자연스러워집니다.

![노멀 오류 수정 전후](images/normal.png)

### 길쭉한 폴리곤

거의 붙어 있는 두 점을 하나로 합쳐 폭이 매우 좁은 면을 없앱니다. 주변 면의 모양에 따라 점을 합치지 않고 나누는 선만 바꾸기도 합니다.

![길쭉한 폴리곤 수정 전후](images/sliver.png)

### 비정상 연결

눈꺼풀에 붙어 있던 눈알을 떼어 냅니다. 연결만 바뀌고 모양은 그대로입니다.

![비정상 연결 수정 전후](images/nonmanifold.png)

## 알아 둘 점

- FBX 파일만 열 수 있습니다. GLB는 아직 지원하지 않습니다.
- 저장한 파일은 블렌더에서 확인했습니다. Unity와 Unreal에서는 아직 확인하지 않았습니다.
- 고친 FBX를 Tripo에 다시 올렸을 때 애니메이션이 리그 유형과 맞지 않는다는 메시지가 나온 사례가 있습니다. 원인은 아직 모릅니다.

## 라이선스

프로그램은 "있는 그대로" 제공되며 어떠한 보증도 하지 않습니다. 이용 조건과 함께 쓴 라이브러리의 고지는 [LICENSE.txt](ModelFixer/LICENSE.txt)에 있습니다.

This software contains Autodesk® FBX® code developed by Autodesk, Inc. Copyright 2019 Autodesk, Inc. All rights, reserved. Such code is provided "as is" and Autodesk, Inc. disclaims any and all warranties, whether express or implied, including without limitation the implied warranties of merchantability, fitness for a particular purpose or non-infringement of third party rights. In no event shall Autodesk, Inc. be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including, but not limited to, procurement of substitute goods or services; loss of use, data, or profits; or business interruption) however caused and on any theory of liability, whether in contract, strict liability, or tort (including negligence or otherwise) arising in any way out of such code.
