# My Coding Lab 설치 안내

My Coding Lab은 파이썬 문법을 단계별로 배우고 백준 문제로 연습하는 데스크톱 앱입니다. 학습 기록은 내 컴퓨터에 저장되며, 선택한 GitHub 동기화를 켜면 지정한 저장소에도 보관합니다. 회원가입이나 로그인은 필요하지 않습니다.

문법 코스의 설명·연습·채점·복습은 Python이 설치되어 있으면 인터넷 없이 사용할 수 있습니다. 백준 페이지와 제출 결과 확인, GitHub 동기화, 자동 업데이트에는 인터넷이 필요합니다.

## 준비물

| 항목 | 필요 여부 | 설명 |
|---|---|---|
| Python 3.10 이상 | **필수** | 코드 실행과 학습 기록 저장에 사용합니다. |
| 백준 아이디 | 권장 | 백준에서 맞은 문제를 학습 기록으로 가져옵니다. |
| Git과 GitHub 저장소 | 선택 | 풀이 업로드나 비공개 학습 기록 동기화를 사용할 때 필요합니다. |

## Windows

현재 개발 폴더에 실행본이 있으면 `release/build/win-unpacked/My Coding Lab.exe`를 바로 실행해도 됩니다. exe만 옮기지 말고 `win-unpacked` 폴더 전체를 유지하세요. 현재 소스를 반영한 실행본을 새로 만들려면 저장소 루트에서 `npm.cmd run package:win`을 실행합니다(Node 24·npm 11 필요). 설치 파일은 `release/build/`에 생성됩니다.

1. **Python 설치**: [python.org](https://www.python.org/downloads/)에서 Python을 받아 설치합니다. 설치 첫 화면 아래의 **Add python.exe to PATH**를 꼭 체크하세요.
2. **앱 받기**: [Releases](https://github.com/ta6197-sys/my-coding-lab/releases/latest)에서 `My-Coding-Lab-Setup-<버전>-x64.exe`를 받습니다.
3. **설치**: 받은 파일을 실행합니다. 서명되지 않은 개인 프로젝트라 "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누르세요.

새 버전이 나오면 앱이 자동으로 받아 두었다가, 앱을 닫을 때 설치합니다.

## Mac (Apple 실리콘: M1 이후)

1. **Python 설치**: [python.org](https://www.python.org/downloads/)에서 macOS용 설치 파일을 받아 설치합니다.
2. **앱 받기**: [Mac 1.21.0 배포](https://github.com/ta6197-sys/my-coding-lab/releases/tag/v1.21.0)에서 `My-Coding-Lab-1.21.0-arm64.dmg`를 받습니다. Windows 1.24.0의 추가 코스·복습 기록·반례 기능은 Mac용 새 버전이 나올 때 제공됩니다.
3. **설치**: DMG를 열고 **My Coding Lab**을 **응용 프로그램** 폴더로 끌어 옮깁니다.
4. **처음 열기**: Apple 인증서로 서명하지 않은 앱이라 처음에는 열리지 않습니다.
   - "확인할 수 없다"는 창이 뜨면 **완료**를 누르고 **시스템 설정 → 개인정보 보호 및 보안**으로 가서 아래쪽의 **그래도 열기**를 누릅니다.
   - "손상되었기 때문에 열 수 없습니다"가 뜨면 터미널에서 아래 명령을 한 번 실행한 뒤 다시 엽니다.

     ```bash
     xattr -dr com.apple.quarantine "/Applications/My Coding Lab.app"
     ```

Mac은 자동 업데이트가 되지 않습니다. 새 버전은 Releases에서 DMG를 다시 받아 덮어쓰면 되고, 학습 기록은 그대로 남습니다. Intel Mac용 설치 파일은 아직 없습니다.

## 처음 실행하면

1. 첫 화면은 **파이썬 문법 코스**입니다. 1단원부터 바로 시작할 수 있습니다.
2. 위쪽의 **학습 홈 → 설정**에서 백준 아이디를 입력하고 **프로필 저장**을 누릅니다. 풀이 저장소는 비워 둬도 됩니다.
3. **Python 실행 확인**을 눌러 `1 + 2 = 3` 메시지가 나오는지 확인합니다.

Python을 찾지 못하면 앱을 열 때 안내 창이 뜹니다. Python을 설치한 뒤 앱을 **완전히 종료했다가** 다시 여세요.

## GitHub에 풀이 올리기 (선택)

맞은 백준 풀이와 통과한 코스 연습을 내 GitHub 저장소에 자동으로 올립니다.

1. [Git](https://git-scm.com/downloads)을 설치합니다.
2. GitHub에 풀이용 저장소를 만들고, 이 컴퓨터에서 그 저장소에 `git push`가 되도록 한 번 로그인해 둡니다.
3. 앱의 **설정 → 풀이 저장소**에 `GitHub아이디/저장소이름`을 입력하고 **프로필 저장**을 누릅니다.

## 내 기록은 어디에 있나요

| 운영체제 | 위치 |
|---|---|
| Windows | `%APPDATA%\boj-ide` |
| Mac | `~/Library/Application Support/boj-ide` |

앱을 지워도 기록 폴더는 남습니다. 완전히 지우려면 이 폴더도 삭제하세요. **학습 홈 → 설정 → 업로드·백업**에서 백업 파일을 만들 수 있습니다.

## 앱이 인터넷에 접속하는 경우

- 앱 안에서 백준·solved.ac 페이지를 열 때
- 풀이 저장소를 지정했을 때 GitHub에 올리거나 가져올 때
- Windows에서 새 버전을 확인할 때 (이 저장소의 Releases)

복습 당시 코드·입력·실행 결과도 기기에 저장되며 백업에 포함됩니다. **다른 PC에서 이어서 하기**를 켜면 이 기록이 지정한 비공개 학습 저장소에도 동기화됩니다. v9 백업은 Windows 1.24.0 이상에서 복원해야 하며, Mac 1.21.0과 공유할 수 없습니다.

## 문제가 생기면

| 증상 | 해결 방법 |
|---|---|
| Python 안내 창이 계속 뜸 | 터미널(Windows는 PowerShell)에서 `python --version`(Mac은 `python3 --version`)이 3.10 이상인지 확인하고, 앱을 완전히 종료했다가 다시 엽니다. |
| GitHub 업로드 실패 | 터미널에서 해당 저장소에 `git push`가 되는지 확인합니다. 실패한 풀이는 다음 업로드 때 다시 올라갑니다. |
| 그 밖의 오류 | [Issues](https://github.com/ta6197-sys/my-coding-lab/issues)에 증상과 운영체제를 적어 주세요. |

## 라이선스

MIT 라이선스입니다. [BOJ-IDE](https://github.com/boj-ide)(junghyunbak)와 Electron React Boilerplate를 바탕으로 만들었습니다. 전문은 설치 폴더의 `LICENSE.txt`와 이 저장소의 `LICENSE`에 있습니다.
