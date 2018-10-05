# 1)Git/Github PR로 이름쓰기 실습

## 실습과정설명 글 및 후기(소감)
1. 프로젝트 오너가 저장소를 생성 <br>
2. `git bash`를 사용하여 원격저장소를 등록 후 `README`파일을 만들어 `push` <br>
3. 팀원 개개인이 저장소를 fork하고 `clone`하여 메시지를 `push`<br>
4. `pull-request` 실행<br>
5. `rebase`실행 후 팀원의 파일 모두 `merge`<br>

* `Push` 방법: `$ git push origin master`
* `Pull Request` 방법: `push`이후 `fork`해서 만들어진 프로젝트 페이지로 이동<br>
		     `New pull-request` 버튼을 클릭  <br>
		     `Pull-request` 보내기<br>
		프로젝트 페이지에서 만들어진 `pull-request` 확인<br>
* `rebase`를 쓰는 이유:  	`commit`을 역사의 한단위 '블럭' 이라 하고 블럭들의 모임을 `tree`라 할때<br>
			내가 쌓은 불럭을 잠시 빼고 나머지 기준이 되는 `tree`를 최신 업데이트 한 후에<br>
			그 위에 다시 내 블럭을 쌓아 올릴때 사용<br>
		    타인의 변경된 `base`위에 추가한 내 데이터를 올리기 위해<br>
		    기존에 있던 내 `base`를 `rewind`하고 `rebase`해 준 후에 합쳐준다<br>
	* 쓰는 방법: <br>	`$ git remote add upstream URL`<br>
			`$ git fetch upstream master`<br>
			`$ git rebase upstream/master`<br>
			  `notepad로 수정`<br>
			`$ git rebase --continue`<br>
			`$ git push origin master -f`<br>

* 소감 <br>
`git`을 사용함으로 오픈소스에 대한 전반적인 이해를 높일 수 있었다. 또한, `github`의 의의를 알게됐다.
### 혼자서 문제를 해결하지 않고 팀원들의 힘을 모아 오류를 해결하는 그 모든것이 `github`다!<br><br>

## `troubleshooting` 사례 설명 (문제해결사례)
1. 기존 `README`파일에 `commit`한 내용이 없어서 오류가 뜸 -> `add`후 `commit`을 해주어야 함
2. 맨 처음 프로젝트 페이지를 가져올 때 clone이 아닌 `remote`를 사용해서 가져와야한다
3. `repository` 생성시 `organization`을 설정 후 생성해야한다
4. `pull request`후 `rebase`를 사용할 때 `README`파일을 수정 후 `rebase --continue`를 진행하고 강제로 `push`를 해야한다.

# 2)uftrace 프로젝트 소개
## `uftrace` 란?

C/C++프로그램을 위한 `tracing` 하는 기능으로, `kernel`의 ftrace framework를 모티브로 `record`하고 `replay`하는 기능이다.

`uftrace`는 
1) 함수가 얼마나 `call` 되었는지 확인 가능하다.
2) A라는 함수 B C를 지정했을때 각각을 P라는 주소로 받아서 p를 콜 => 어떤 함수가 들어와서 `call`되었는지 `call time trace`, `exclusive time` 를 확인 가능하여 
 모르는 소스를 확인하기도 쉽다는 장점이 있다.
3) `call` 수 또는 시간이 많이 걸리는 함수를 기준으로 줄 세워서,  `graphic`적으로도 `tracing` 확인이 가능하다.

`uftrace`의 강점은  `User` + `Lib` + `Kernel`을 `tracing` 가능(잘 모르는 `lib`의 문제도 `uftrace`가 실행의 문제점을 파악해줘서 해결 가능)하다


## `virtualbox` + `ubuntu server` 세팅법

1. `virtualbox`(VirtualBox-5.2.18-124319-Win.exe)와 `ubuntu server`(ubuntu-18.04.1-live-server-amd64.iso)설치 후 Oracle VM VirtualBox 관리자를 실행한다.
2. [새로만들기]를 누르고 가상머신의 이름을 `linux` 종류를 `Linux`로 설정하고 버전을 `Ubuntu (64-bit)`로 설정한다.
3. 가상머신에 할당할 `RAM`크기를 `4096MB`로 설정한다.
4. 새 가상 하드디스크를 만든다.
5. 하드디스크의 파일종류를 `VID`로 설정한다.
6. 동적할당으로 하드드라이브에 저장한다.
7. 파일 위치를 설정하고 새 가상 하드디스크의 크기를 `20GB`로 설정한 후 만들기를 누른다.
8. 설치된 Ubuntu server를 확인하고 [설정]에 들어간다.
9. [설정] -> [저장소]의 컨트롤러:IDE의 광학드라이브를 `ubuntu-18.04.1-live-server-amd64.iso`로 설정한 후 확인을 누르면 셋팅이 완료된다.

## `uftrace` 설치방법
1.	`Git Bash`창을 킨다.
2.	`$ sudo apt-get install build-esential git libelf-dev pkg-config`

`sudo` 권한으로 `build-esential` 을 설치한다.
3.	`$ sudo apt-get update && sudo apt-get –y upgrade`
`sudo` 권한으로 `update`를 실행하고 `upgrade`를 진행한다.
4.	`$ mkdir git && cd git`
디렉터리 `git`을 생성하고 `git`으로 이동한다.
5.	`$ git clone https://github.com/namhyung/uftrace.git` 으로 해당 주소를 클론한다.
6.	`$ cd uftrace && make && sudo make install`
`uftrace`로 이동하고 `make`한다. 그리고 `make install`한다.
7.	`$ cd test && -pg s-abc.c && ../uftrace ./a.out && cat s-abc.c`
`test`로 이동하고 위 설정을 입력하여 `uftrace`의 설치를 완료한다.

	## uftrace 사용법
	주어진 데이터 파일에서 `$ uftrace + 명령어(중에 알고자 하는 방향에 맞게 선택)`로 사용한다.
1.	`$ uftrace -A fib@arg1 -R fib@retval fibonacci 5`
C/C++의 실행 흐름에서 `function call`을 `tracing`하여 함수의 각 실행과정에서 걸리는 시간과 함수의 각 문장의 호출 횟수를 확인. 리턴 값을 `tracing`하여 `return value`를 `tracing`.
2.	`$ uftrace report -s call`
실행에 걸린 `Total time`과 `Self Time`, 또한 각 `function`이 호출된 `call count` 확인.
3.	`$ uftrace graph`
재호출된 함수와 `Total time, hit count` 확인
4.	`$ uftrace dump –chrome`
`.jason`의 `data`를 `tracing`한다.




 

# 3)`uftrace osseu17` 실습 설명

* CASE1. `$ uftrace info`

주어진 데이터 파일에 있는 정보 문서를 읽어준다.

* CASE2. `$ uftrace replay`

 주어진 데이터 파일에서 함수를 추적하여 하나하나 인쇄한다.

`$ uftrace replay -D #(number)` : DEPTH=#인 함수를 추적하여 보여준다.

* CASE3. `$ uftrace report`

 이 명령은 주어진 데이터 파일에서 추적 데이터를 수집하고 통계를 인쇄한다. 요약정보, 기본적인 기능의 통계를 보여준다.

 `$ uftrace report -s self` : `waiting` 시간을 배제하고 오래 걸리는 순서대로 정렬 

 
* CASE4. `$ uftrace graph`

 함수 이름을 생략하면 main이 사용되고 해당 기능을 실행하는데 소요된 총 시간을 보여준다. 

따라서, 아무리 많음 함수가 실행이 되더라도 한 줄로 뜸

 `$ uftrace graph ultra_scan` : 많이 불리는 함수를 모아서 볼 수 있음

 

* CASE5. 크롬에서 .json파일 로드하기

`chrome://tracing`에서 `<uftrace-osseu17-master/chrome_tracing_examples>`에 있는 `clang_internal.json`파일을 로드한다.

크롬의 문제로 렉걸림 발생.

 


