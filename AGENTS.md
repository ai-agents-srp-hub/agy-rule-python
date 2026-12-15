# Python 스크립트 작성 및 리팩토링 규칙 (Python Script Rules)

## 1. 개요 및 목적 (Context & Purpose)
`shellscripts` 저장소 등 Linux/macOS CLI 환경에서 실행되는 Python 기반 도구의 일관된 인터페이스 품질, 폐쇄망 및 최소 환경에서의 무의존 실행 호환성, 런타임 안정성(명령어 인젝션 차단, 시그널 안전 종료, 스레드 안전성)을 보장하기 위한 개발 및 리팩토링 표준을 정의합니다.

## 2. 핵심 준수 사항 (Core Constraints)

### 2.1 스크립트 및 자동완성(`.completion`) 파일 쌍 동시 생성
- 실행 가능한 Python 스크립트(`#!/usr/bin/env python3`, 확장자 없음 또는 `.py`)를 신규 작성하거나 CLI 옵션을 변경할 때는 반드시 대응하는 Bash 자동완성 파일(`<스크립트명>.completion`)을 1:1 쌍으로 동시에 생성 및 현행화하십시오.

### 2.2 상단 헤더 메타데이터 및 섹션 분리 규격
- **사용자 정보 및 사용법 (User Information & Usage)**:
  - 실행 스크립트와 `.completion` 파일 최상단에는 반드시 동일한 포맷의 메타데이터 헤더를 포함하십시오.
  - `@author`, `@title`, `@description`, `@license`, `@since`, `@desc`(지원 OS 및 최소 Python 버전 명시), `@installation` 항목을 누락 없이 작성하십시오.
  - `@title`은 기본 템플릿 문구를 지양하고 실제 스크립트의 기능과 역할을 정확히 반영하십시오.
- **Bash 자동완성 파라미터 설명**:
  - `COMP_WORDS`, `COMP_CWORD`, `COMP_LINE`, `COMPREPLY` 및 `$1`, `$2`, `$3`에 대한 설명 섹션은 **오직 Bash 자동완성(`.completion`) 파일에만 작성**하고, Python 실행 스크립트 파일에는 포함하지 마십시오.

### 2.3 파라미터 및 옵션 명명 규칙 (Long Option 전용, 엄격 준수)
- **Long Option 전용**: 모든 파라미터와 옵션은 반드시 이중 하이픈 기반의 **Long Option**(`--option`, `--file`, `--help`, `--target` 등)만 사용하십시오.
- **Short Option 절대 사용 금지**: 단일 하이픈 기반의 **Short Option(`-o`, `-f`, `-h` 등)은 일절 허용하지 않습니다**.
- **`argparse` 사용 시 `-h` 자동 등록 차단**:
  - `argparse.ArgumentParser(add_help=False)`를 반드시 지정하여 기본 `-h` 옵션이 자동 등록되지 않도록 차단하고, `--help`만 명시적으로 등록하십시오.
- **적용 범위 (예외 없음)**:
  - 도움말 출력(`help()` / `--help`만 허용, `-h` 배제)
  - CLI 인자 파싱 로직 (`ArgumentParser` 또는 커스텀 파서)
  - Bash 자동완성 스크립트(`.completion`) 후보 단어 목록
  - `README.md` 파라미터 명세 표 및 사용 예시

### 2.4 표준 라이브러리 전용(Stdlib-only) 및 Python 버전 호환성
- **외부 패키지 무의존 원칙**: `shellscripts` 내 단일 CLI 도구는 폐쇄망·최소 설치 서버에서도 별도 `pip install`이나 가상환경 없이 즉시 실행되어야 하므로 **Python 3 표준 라이브러리(Stdlib-only)**만 사용하십시오.
- **버전 호환성**: `#!/usr/bin/env python3` 선언을 준수하며, Ubuntu 18.04+ / Rocky 8+ 등 레거시 LTS 환경까지 지원할 수 있도록 **Python 3.8+** 문법과 타입 표기(`from __future__ import annotations` 또는 `typing.List`, `typing.Optional` 등)를 준수하십시오.

### 2.5 보안·안정성 및 입출력 규격 준수
1. **안전한 외부 명령 호출 (`subprocess.run`)**:
   - 외부 명령어나 패키지 매니저(`dpkg-query`, `rpm`, `dnf`, `curl` 등)를 호출할 때는 반드시 `subprocess.run(["cmd", arg1, ...], shell=False, timeout=...)` 형태로 리스트 인자를 전달하십시오.
   - `shell=True` 사용으로 인한 쉘 인젝션 및 단어 분리 위험을 원천 차단하십시오.
2. **명확한 데이터 모델 (`dataclasses`)**:
   - 전역 가변 상태에 의존해 함수 결과를 주고받지 말고, `@dataclass`로 입출력 구조체를 명확히 정의하십시오.
3. **표준 출력(`stdout`)과 표준 에러(`stderr`) 분리 및 종료 코드**:
   - 데이터/보고서 출력(`stdout`)과 진단·오류·진행 시각화(`stderr`, `file=sys.stderr`)를 명확히 분리하십시오.
   - 정상 종료 시 `sys.exit(0)`(또는 `main()` 반환 `0`), 실패 시 명시적 비-0 종료 코드(`sys.exit(1)` 등)를 반환하십시오.

### 2.6 스크립트 파일 버전 변수 선언 (`SCRIPT_FILE_VERSION`)
- **필수 선언**: Python 스크립트 최상단 상수 영역에 `SCRIPT_FILE_VERSION = "..."` 변수를 반드시 지정하십시오.
- **버전 형식**: 값은 `'년(4).월(2).일(2).순서'` (예: `"2026.11.26.1"`) 형태를 따릅니다.
- **순서 산정 기준**: `'순서'`는 동일한 파일에 대해 같은 날(`YYYY.MM.DD`)에 `commit`한 번호를 의미합니다.
- **수정 시 필수 점검**: 부분 편집 시에도 커밋 전 `git diff` 확인 단계에서 `SCRIPT_FILE_VERSION` 갱신 여부를 반드시 대조하십시오.

### 2.7 장시간 작업 및 원격 통신 실시간 진행 시각화 및 병렬성 (필수)
- **필수 적용 대상**: 원격 API/네트워크 통신(`urllib.request`), 패키지 매니저 원격 조회, 대용량 파일 처리 등 처리에 시간이 소요되는 모든 기능에는 **반드시** 회전 스피너(`⠋ ⠙ ⠹ ⠸ ⠼ ⠴ ⠦ ⠧ ⠇ ⠏`)와 경과 시간(`(Ns)`)을 실시간으로 갱신하여 진행 중임을 직관적으로 시각화하십시오.
- **스레드 기반 구현 및 `stderr` TTY 분리**:
  - `threading.Thread`와 `threading.Event`를 사용하여 서브셸 포크 없이 깔끔하게 스피너를 구현하십시오.
  - `stdout` 파이프나 `--output` 보고서 파일이 제어문자로 오염되지 않도록 반드시 `sys.stderr.isatty()` 환경에서만 스피너를 출력하고 `--verbose` 디버그 로그와 충돌하지 않도록 제어하십시오.
- **단계별 상태 유지 및 시그널 안전 종료**:
  - 다단계/폴백 작업 시 각 단계의 진행 상태를 `진행 중...` → `✓ 완료` / `✗ 실패`로 구분 표시하고, 전체 항목 출력 전 임시 진행 줄을 깨끗이 정리(`clear_progress`)하십시오.
  - `SIGINT` / `SIGTERM` 시그널 핸들러(`signal.signal`)에서 종료 이벤트를 즉시 설정하고 스피너 스레드를 `join()`하여 잔여 출력 없이 안전 종료하십시오.
- **병렬 처리 권장**: 다수의 독립적인 원격 API 조회 시 `concurrent.futures.ThreadPoolExecutor`를 활용해 대기 시간을 단축하되, 출력 순서 보존 및 `stderr` 스피너 스레드 안전성을 보장하십시오.

## 3. 코드 패턴 및 사례 (Good vs Bad Examples)

### 3.1 CLI 옵션 파싱 (`argparse`, Long Option 전용)

#### 올바른 패턴 (Good - Long Option 전용)
```python
import argparse
import sys

def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(add_help=False)
    parser.add_argument("--file", dest="target_file", default="")
    parser.add_argument("--verbose", action="store_true")
    parser.add_argument("--help", action="store_true")

    args, unknown = parser.parse_known_args()
    if unknown:
        print(f"[ERROR] 알 수 없는 옵션입니다: {' '.join(unknown)}", file=sys.stderr)
        sys.exit(1)
    if args.help:
        print_help()
        sys.exit(0)
    return args
```

#### 지양해야 할 패턴 (Bad - 기본 `-h` 허용 및 Short Option 혼용)
```python
# 위반: add_help=True(기본값)로 인해 -h Short Option이 자동 생성됨
parser = argparse.ArgumentParser()
parser.add_argument("-f", "--file")  # 위반: -f Short Option 제공
```

### 3.2 안전한 외부 명령 호출 (`subprocess.run`)

#### 올바른 패턴 (Good)
```python
import subprocess

def run_command(cmd: list[str], timeout: int = 15) -> subprocess.CompletedProcess[str]:
    return subprocess.run(
        cmd,
        shell=False,
        stdout=subprocess.PIPE,
        stderr=subprocess.PIPE,
        text=True,
        timeout=timeout,
        check=False,
    )
```

#### 지양해야 할 패턴 (Bad)
```python
# 위반: shell=True 및 문자열 결합으로 인한 명령어 인젝션 위험
subprocess.run(f"dpkg-query -W {pkg_name}", shell=True)
```

### 3.3 스레드 기반 진행 시각화 패턴 (`StepSpinner`)

#### 올바른 패턴 (Good)
```python
import sys
import threading
import time
from typing import Optional

class StepSpinner:
    FRAMES = ("⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏")

    def __init__(self, enabled: bool = True) -> None:
        self.enabled = enabled and sys.stderr.isatty()
        self._stop_event = threading.Event()
        self._thread: Optional[threading.Thread] = None
        self._label = ""
        self._start_ts = 0.0
        self._line_count = 0

    def start(self, label: str) -> None:
        self.stop_line(clear_only=True)
        self._label = label
        self._start_ts = time.monotonic()
        if not self.enabled:
            return
        self._stop_event.clear()
        self._thread = threading.Thread(target=self._spin, daemon=True)
        self._thread.start()

    def _spin(self) -> None:
        idx = 0
        while not self._stop_event.is_set():
            elapsed = int(time.monotonic() - self._start_ts)
            frame = self.FRAMES[idx % len(self.FRAMES)]
            sys.stderr.write(f"\r\033[K  \033[36m{frame}\033[0m {self._label}: \033[2m진행 중... ({elapsed}s)\033[0m")
            sys.stderr.flush()
            idx += 1
            self._stop_event.wait(0.15)

    def stop(self, result_text: str = "완료", ok: bool = True) -> None:
        self.stop_line(clear_only=False, result_text=result_text, ok=ok)

    def stop_line(self, clear_only: bool = False, result_text: str = "완료", ok: bool = True) -> None:
        if self._thread is not None:
            self._stop_event.set()
            self._thread.join(timeout=1.0)
            self._thread = None
        if not self.enabled:
            return
        if clear_only:
            sys.stderr.write("\r\033[K")
            sys.stderr.flush()
            return
        elapsed = int(time.monotonic() - self._start_ts)
        mark, color = ("✓", "\033[1;32m") if ok else ("✗", "\033[1;33m")
        sys.stderr.write(f"\r\033[K  {color}{mark}\033[0m {self._label}: {color}{result_text}\033[0m ({elapsed}s)\n")
        sys.stderr.flush()
        self._line_count += 1

    def clear_all(self) -> None:
        self.stop_line(clear_only=True)
        if not self.enabled:
            return
        while self._line_count > 0:
            sys.stderr.write("\033[1A\033[K")
            self._line_count -= 1
        sys.stderr.flush()
```

## 4. 예외 및 주의사항 (Exceptions & Edge Cases)
- **외부 유틸리티 내부 호출**: 스크립트 내부에서 호출하는 외부 표준 명령어(`grep -q`, `rpm -q`, `dnf -C` 등) 고유의 인수는 해당 도구의 CLI 문법을 준수하되, 작성하는 Python 스크립트 자체의 CLI 인터페이스는 반드시 Long Option만을 제공해야 합니다.
- **자동완성 등록 경로**: 수동 등록 명령어를 문서화하지 말고, 시스템 표준 자동완성 설치는 항상 `scriptctl`에 위임하십시오.
