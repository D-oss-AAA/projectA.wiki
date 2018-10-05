# 1)Git/Github PR로 이름쓰기 실습

## 실습과정설명 글 및 후기(소감)
프로젝트 오너가 저장소를 생성 <br>
`git bash`를 사용하여 원격저장소를 등록 후 `README`파일을 만들어 `push` <br>
팀원 개개인이 저장소를 fork하고 `clone`하여 메시지를 `push`<br>
`pull-request` 실행<br>
`rebase`실행 후 팀원의 파일 모두 `merge`<br>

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
	  쓰는 방법: <br>	`$ git remote add upstream URL`<br>
			`$ git fetch upstream master`<br>
			`$ git rebase upstream/master`<br>
			  `notepad로 수정`<br>
			`$ git rebase --continue`<br>
			`$ git push origin master -f`<br>

소감) github 프로그램의 의의를 알게됐다.<br>
        혼자서 문제를 해결하지 않고 팀원들의 힘을 모아 오류를 해결하는 그 모든것이 github다!<br>
(Push하는방법, Pull Request 방법, rebase을 쓰는이유와 방법 포함)
-troubleshooting 사례 설명 (문제해결사례)
1. 기존 README파일에 commit한 내용이 없어서 오류가 뜸 -> add후 commit을 해주어야 함
2. 맨 처음 프로젝트 페이지를 가져올 때 clone이 아닌  remote를 사용해서 가져와야한다
3. repository 생성시 organization을 설정 후 생성해야한다
4. pull request후 rebase를 사용할 때 README파일을 수정 후 rebase --continue를 진행하고 강제로 push를 해야한다.
(다양한 문제상황들 써주시면 더 좋습니다!)

 

2)uftrace 프로젝트 소개

-uftrace 란?

-virtualbox + ubuntu server 세팅법

-uftrace 설치방법

-uftrace 사용법

 

참고자료 및 링크:

github.com/namhyung/uftrace/wiki

https://github.com/namhyung/uftrace/blob/master/README.md

https://www.dropbox.com/s/db4frhwsmu3riho/kosslab%EC%84%B8%EB%AF%B8%EB%82%98_uftrace%EC%86%8C%EA%B0%9C.pdf?dl=0

https://www.dropbox.com/s/cppqy79yiwbadh3/uftrace.pdf?dl=0

 

3)uftrace osseu17 실습 설명(몇개case)

github.com/taeung/uftrace-osseu17

접속하고 받을수있는 example중에서

몇개 선택해서 설명해주는 글 작성

 

 

질문은 메일 및

rebase이슈 및 질문 전화 가능

(지금 4시~ 저녁 6시 이전, 저녁 9시이후)

010-9915-8092

 

감사합니다

송태웅 드림

