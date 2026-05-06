# Git 기초 명령어 정리

## Git이란?

Git은 소스 코드의 변경 이력을 관리하는 분산 버전 관리 시스템입니다.

## 기본 명령어

### 저장소 초기화 및 클론
```bash
git init          # 새 저장소 초기화
git clone <url>   # 원격 저장소 복제
```

### 변경 사항 관리
```bash
git status        # 현재 상태 확인
git add .         # 모든 변경 파일 스테이징
git add <file>    # 특정 파일 스테이징
git commit -m "메시지"  # 커밋 생성
```

### 브랜치
```bash
git branch            # 브랜치 목록 확인
git branch <name>     # 새 브랜치 생성
git checkout <name>   # 브랜치 이동
git merge <name>      # 브랜치 병합
```

### 원격 저장소
```bash
git remote add origin <url>  # 원격 저장소 연결
git push origin main         # 원격에 푸시
git pull origin main         # 원격에서 풀
```

## Git 작업 흐름

1. 작업 디렉토리에서 파일 수정
2. `git add`로 변경 사항 스테이징
3. `git commit`으로 변경 이력 저장
4. `git push`로 원격 저장소에 업로드
