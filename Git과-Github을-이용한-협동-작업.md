# Git과 Github을 이용한 협동 작업
여러 사람이 코드를 작업하는데 Git과 Github이 필수적이라는 것을 느꼈기 때문에 팀에서는 이들을 도입하여 아래와 같은 과정을 통해서 코드를 작업한다.

1. 기존 작업 가져오기
2. 새 브랜치 만들기
3. 작업하기 + add & commit
4. 작업한 내용 push하기
5. push한 작업 pull request 요청하기
6. 필요가 없어진 브랜치 삭제하기

## 1. 기존 작업 가져오기
작업 수행 전 기존 작업자들이 반영해놓은 것들을 따라잡기 위해 원격 저장소와 로컬 저장소를 동기화합니다.
```console
git pull
```

## 2. 브랜치 만들기
기존의 작업물에 영향을 주지 않기 위해 새로운 브랜치를 생성하여 작업을 진행합니다.
```console
git branch <새 브랜치 이름>
```

새로 생성한 브랜치로 옮깁니다.
```console
git checkout <생성한 브랜치 이름>
```

## 3. 작업하기 + add & commit
새롭게 생성한 브랜치에서 작업을 수행하고 자유롭게 add와 commit을 수행합니다.

## 4. 작업한 내용 push하기
로컬에서 작업한 내용들을 원격 저장소, 즉 Github에 업로드합니다.
```console
git push
```

## 5. push한 작업 pull request 요청하기
작업한 브랜치가 Github에 등록됐다면 해당 브랜치에 대한 pull request를 요청합니다.  
프로젝트 Github페이지의 "Pull requests" > "New Pull request" 에서 등록한 브랜치에 대한 pull request 생성.  
그렇게 생성된 pull request는 검토를 거쳐 main 브랜치에 병합될 것임.

## 6. 필요가 없어진 브랜치 삭제하기
작업했던 브랜치가 main 브랜치에 병합됐다면 그 역할을 다하였으므로 삭제해줍니다.
```console
git branch -d <브랜치명>
```