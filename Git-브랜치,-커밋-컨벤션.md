## 브랜치 전략

- 기능별로 feature 브랜치에서 작업하고 develop 브랜치에 머지
- 배포 전에 release 브랜치에서 최종 배포 작업 완료 후 메인 브랜치에 머지
- 머지는 머지~ 머지는 머지~(2명 이상의 리뷰를 받아야 가능)

```
main - develop - feature 
     - release 
```

## 커밋 컨벤션

- 커밋 메세지는 한글로 작성
- 이슈에 대한 레퍼런스는 PR에서~

```
feat : 새로운 기능 추가
fix : 버그 수정
docs : 문서 수정
style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
refactor : 코드 리펙토링
test : 테스트 코드, 리펙토링 테스트 코드 추가
chore : 빌드 업무 수정, 패키지 매니저 수정
resource: Asset 추가
remove: 파일, 코드, 리소스 제거
```