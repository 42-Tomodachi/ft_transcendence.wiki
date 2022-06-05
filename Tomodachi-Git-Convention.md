# ft_transcendence git convention
> 프로젝트 협업에 필요한 최소한의 git convention 규칙

## git commit convection

- `[FE / BE {#이슈넘버}] {커밋 타입}: {내용}`
- ex. `[FE #13] chore: init commit`

### 커밋 타입 
- Feat: 새로운 기능 추가
- Fix: 버그 수정
- Refactor: 코드 리팩토링
- Design: CSS등 사용자 UI 디자인 변경
- Test: 테스트 코드 추가
- Chore: 빌드 테스트 업데이트, 패키지 매니저 설정 (프로덕션 코드 변경 X)
- Docs: 코드가 아닌 문서를 수정한 경우
- Rename: 파일 혹은 폴더명을 수정하거나 위치(경로)를 변경
- Remove: 파일을 삭제하는 작업만 수행
### 참고 링크
[참고 블로그 글](https://overcome-the-limits.tistory.com/entry/%ED%98%91%EC%97%85-%ED%98%91%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-git-%EC%BB%A4%EB%B0%8B%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)

## git branch convection
- 최초 main브랜치에서 FE-main, BE-main으로 분기해서 팀별 main 브랜치에 pr
- 각 main 브랜치에 pr할 때는 branch rule이 적용이 되있어야 함
- `FE / BE-{#이슈넘버}-{기능}`
- ex. `FE-#14-make-readme`
