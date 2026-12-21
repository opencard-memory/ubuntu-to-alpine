# ubuntu-to-alpine

Alpine Linux 3.20의 BusyBox /bin/sh에서 Ubuntu식 명령을 apk와 OpenRC 명령으로 바꿔 실행합니다. Bash와 Python은 필요 없습니다.

> Used by [OpenCard Web Cloud](https://cloud.opencard.uk) — a free Nano Alpine Linux cloud container.
> English introduction: see [English](#english) below.

## 설치와 제거

```sh
chmod +x ubuntu-to-alpine
./ubuntu-to-alpine -n "apt update && apt install -y curl"
sudo ./ubuntu-to-alpine --install
apt list --installed
sudo /usr/local/bin/ubuntu-to-alpine --uninstall
```

sudo가 없으면 root 셸에서 sudo를 빼고 실행하세요. 설치 없이 직접 실행할 수도 있습니다. 패키지 변경 등에는 별도로 root 권한이 필요합니다.

본체는 /usr/local/bin/ubuntu-to-alpine에, 아래 링크는 /usr/bin에 설치합니다.

```text
apt apt-get apt-cache apt-mark aptitude dpkg dpkg-query
add-apt-repository apt-key ufw systemctl service useradd
deluser addgroup delgroup update-alternatives lsb_release
update-grub update-grub2 update-rc.d invoke-rc.d netplan
```

기존 파일과 링크, 표준 PATH에 있는 명령은 건너뜁니다. 건너뛴 이름은 본체로 직접 호출하세요. 제거 시 본체를 직접 가리키는 위 링크만 지우고 관리 표시가 있는 본체를 제거합니다. 다른 버전으로 바꾸려면 먼저 제거하세요.

## 사용법

| 입력 | 동작 |
| --- | --- |
| `ubuntu-to-alpine apt install -y curl` | 변환을 stderr에 표시한 뒤 실행 |
| `ubuntu-to-alpine -n 'apt update && apt install -y curl'` | 변환문만 stdout에 출력 |
| `ubuntu-to-alpine -c apt upgrade` | y 또는 yes로 승인하면 실행 |
| `ubuntu-to-alpine` | 한 줄씩 입력, exit 또는 quit로 종료 |
| `ubuntu-to-alpine -h`, `-v` | 도움말, 버전 |

설치한 링크에서는 옵션이 해당 명령에 전달됩니다. 미리보기와 확인은 본체에서 사용하세요.

## 변환표

| Ubuntu | Alpine |
| --- | --- |
| apt, apt-get, aptitude의 update / upgrade | apk update / upgrade |
| install / remove / purge / autoremove | apk add / del / del / del, -y 생략 |
| search / show / list --installed | apk search / info / info |
| apt-cache policy | apk policy |
| apt clean | `rm -rf /var/cache/apk/*` |
| dpkg, dpkg-query의 -l / -W / -L | apk info / info / info -L |
| systemctl start, stop, restart, reload, status | rc-service 서비스 작업 |
| systemctl is-active / daemon-reload / list-units | rc-service 서비스 status / true / rc-status |
| systemctl enable / disable | rc-update add 서비스 default / rc-update del 서비스 |
| service, invoke-rc.d | rc-service 서비스 작업 |
| update-rc.d 서비스 defaults, enable / remove, disable | 부팅 등록 / 해제 |
| useradd -m -r -s SHELL -G G1,G2 USER | busybox adduser -D -S -s SHELL -G G1 USER 후 G2에 추가 |
| usermod -aG USER GROUP | busybox addgroup USER GROUP |
| adduser, deluser, addgroup, delgroup | 같은 이름의 BusyBox 명령 |
| lsb_release -a, -d, -r, -c | /etc/alpine-release 기반 출력, 코드명 n/a |

서비스는 ssh→sshd, cron→crond, mysql→mariadb, redis-server→redis로 바꿉니다. OpenRC와 해당 서비스 스크립트가 있어야 합니다.

패키지는 build-essential→build-base, python3-pip→py3-pip, libssl-dev→openssl-dev 등으로 바꿉니다. 전체 목록은 본체의 pairs에 있습니다. 미등록 이름은 유지하며 미등록 -dev에는 경고합니다.

## 한계와 주의사항

- 셸 문자열은 신뢰하는 입력만 사용하세요. 모르는 명령도 /bin/sh로 실행합니다. 바깥 셸이 먼저 실행하지 않도록 복합 명령은 작은따옴표로 감싸세요.
- 예시로 `ubuntu-to-alpine -n 'sudo apt update && apt show "$(dpkg -l | head -1)" 2>/dev/null >out'`을 사용할 수 있습니다. 한 줄의 sudo, &&, ||, ;, 파이프, 따옴표, $(), 일반 리다이렉션을 처리합니다. 공백과 리다이렉션 위치는 정규화됩니다. 셸 전체 문법, 제어문, here document, 백틱, 주석, 복잡한 옵션은 지원하지 않습니다.
- 여러 인자로 전달하면 각 값을 문자 그대로 취급합니다. 실제 종료 코드는 셸 규칙을 따릅니다. 파이프는 마지막 명령 기준입니다. 확인 취소는 1, 변환 오류는 2입니다.
- dpkg -i, apt-mark, apt-key, add-apt-repository, update-grub 계열, netplan은 안내 후 1을 반환합니다. update-alternatives는 실제 명령이 있을 때만 호출합니다.
- ufw와 해당 서비스는 안내만 합니다. community 활성화 후 apk add ufw를 검토하세요. 실제 ufw 경로를 확인하거나 iptables, awall을 사용하세요.
- purge와 autoremove는 apk del로만 바뀝니다. 인자 없는 자동 정리나 설정 삭제는 보장하지 않습니다. clean은 캐시를 삭제합니다. 저장소에 따라 패키지가 없거나 기능이 다를 수 있습니다.
- useradd는 암호를 설정하지 않습니다. -m이 없으면 -H로 홈 생성을 생략합니다. -G의 첫 그룹은 기본 그룹이며 추가 그룹 등록 실패 시 계정은 남습니다. 그룹은 미리 생성하세요.
- usermod는 본체에서만 변환하며 이 도구의 순서는 USER GROUP입니다. 일반 Linux usermod의 GROUP USER 순서와 다릅니다.

MIT © 2026 이지훈

---

## English

`ubuntu-to-alpine` runs Ubuntu/Debian-style commands on Alpine Linux 3.20's BusyBox `/bin/sh` by translating them to `apk` and OpenRC commands. It needs no Bash and no Python.

Used by [OpenCard Web Cloud](https://cloud.opencard.uk) — a free Nano Alpine Linux cloud container.

### Install and remove

```sh
chmod +x ubuntu-to-alpine
./ubuntu-to-alpine -n "apt update && apt install -y curl"
sudo ./ubuntu-to-alpine --install
apt list --installed
sudo /usr/local/bin/ubuntu-to-alpine --uninstall
```

Without `sudo`, run the commands as root and drop `sudo`. You can also run the script directly without installing it. Package changes need root privileges.

The script itself is installed at `/usr/local/bin/ubuntu-to-alpine`, and the command links below are installed in `/usr/bin`.

```text
apt apt-get apt-cache apt-mark aptitude dpkg dpkg-query
add-apt-repository apt-key ufw systemctl service useradd
deluser addgroup delgroup update-alternatives lsb_release
update-grub update-grub2 update-rc.d invoke-rc.d netplan
```

Existing files and links, and commands already in the standard `PATH`, are skipped. Call the script directly for skipped names. Uninstall removes only the links that point at the script and removes the script itself when it carries the management marker. To switch to another version, remove the current one first.

### Usage

| Input | Behavior |
| --- | --- |
| `ubuntu-to-alpine apt install -y curl` | Shows the translation on stderr, then runs it |
| `ubuntu-to-alpine -n 'apt update && apt install -y curl'` | Prints the translated command only to stdout |
| `ubuntu-to-alpine -c apt upgrade` | Runs after approval with `y` or `yes` |
| `ubuntu-to-alpine` | Reads commands one line at a time; `exit` or `quit` ends it |
| `ubuntu-to-alpine -h`, `-v` | Help, version |

When called through an installed link, options are passed to that command. Use the main script for previews and confirmation prompts.

### What it translates

| Ubuntu | Alpine |
| --- | --- |
| `apt`, `apt-get`, `aptitude` update / upgrade | `apk update` / `apk upgrade` |
| install / remove / purge / autoremove | `apk add` / `del` / `del` / `del`, dropping `-y` |
| search / show / list --installed | `apk search` / `info` / `info` |
| `apt-cache policy` | `apk policy` |
| `apt clean` | `rm -rf /var/cache/apk/*` |
| `dpkg`, `dpkg-query` -l / -W / -L | `apk info` / `info` / `info -L` |
| `systemctl start`, `stop`, `restart`, `reload`, `status` | `rc-service <service> <action>` |
| `systemctl is-active` / `daemon-reload` / `list-units` | `rc-service <service> status` / `true` / `rc-status` |
| `systemctl enable` / `disable` | `rc-update add <service> default` / `rc-update del <service>` |
| `service`, `invoke-rc.d` | `rc-service <service> <action>` |
| `update-rc.d <service> defaults`, enable / remove, disable | add to / remove from boot |
| `useradd -m -r -s SHELL -G G1,G2 USER` | `busybox adduser -D -S -s SHELL -G G1 USER`, then add G2 |
| `usermod -aG USER GROUP` | `busybox addgroup USER GROUP` |
| `adduser`, `deluser`, `addgroup`, `delgroup` | BusyBox commands of the same name |
| `lsb_release -a`, `-d`, `-r`, `-c` | Output based on `/etc/alpine-release`; codename `n/a` |

Service names are rewritten: ssh→sshd, cron→crond, mysql→mariadb, redis-server→redis. OpenRC and the matching service script must be present.

Package names are mapped as well: build-essential→build-base, python3-pip→py3-pip, libssl-dev→openssl-dev, and more. The full list lives in `pairs` inside the script. Unknown names are kept, and unknown `-dev` names get a warning.

### Limitations and notes

- Only run shell strings you trust. Unknown commands are still executed through `/bin/sh`. Wrap compound commands in single quotes so the outer shell does not run them first.
- One-line `sudo`, `&&`, `||`, `;`, pipes, quotes, `$()`, and plain redirection are handled; whitespace and redirection positions are normalized. Full shell syntax, control flow, here-documents, backticks, comments, and complex options are not supported.
- Separate arguments are treated literally. Exit codes follow shell rules; for pipes, the last command's code is used. Declining a confirmation returns 1, and a translation error returns 2.
- `dpkg -i`, `apt-mark`, `apt-key`, `add-apt-repository`, the update-grub family, and netplan print guidance and return 1. `update-alternatives` is called only when the real command exists.
- `ufw` and its service only print guidance. Consider enabling the community repository and running `apk add ufw`, and check the real ufw path or use iptables or awall.
- `purge` and `autoremove` only become `apk del`; automatic cleanup without arguments and removal of configuration files are not guaranteed. `clean` removes the cache. Packages may be missing or behave differently depending on the repository.
- `useradd` does not set a password. Without `-m`, `-H` skips home directory creation. The first group in `-G` becomes the primary group, and if adding extra groups fails the account is left in place. Create groups beforehand.
- `usermod` is translated only in the main script, and this tool's order is `USER GROUP`, the reverse of standard Linux `usermod` (`GROUP USER`).

MIT © 2026 이지훈