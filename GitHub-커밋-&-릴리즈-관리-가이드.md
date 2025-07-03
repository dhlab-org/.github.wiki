## ✅ 커밋 메시지 규칙 (Gitmoji 스타일)
- 커밋 메시지는 [Gitmoji 공식 사이트](https://gitmoji.dev/)의 이모지만 사용
- 메시지는 ~한다로 끝나는 **명령형** 문장으로 작성

예:
```
git commit -m "✨ 로그인 기능을 추가한다"
git commit -m "🐛 로그인 오류를 수정한다"
```

> [!TIP]
> ⚠️ 커밋 메시지는 릴리즈 노트에 직접 반영되지 않으므로 간결하게 작성해도 무방.

---

## ✅ Pull Request 작성 규칙

릴리즈 노트 자동 생성을 위해 PR 제목은 반드시 **다음 형식 중 하나**를 따라야 함:

```
<타입>: <변경 요약>
```

예:

```
feat: 회원가입 기능 구현
fix: 로그인 실패시 메시지 표시 오류 수정
```

#### 사용 가능한 타입 목록
Prefix | 설명
-- | --
feat: | 새로운 기능 추가
fix: | 버그 수정
refactor: | 리팩터링
docs: | 문서 변경
style: | UI/스타일 변경
test: | 테스트 코드 추가/수정
chore: | 설정, 빌드 등 기타 작업

> [!TIP]  
> ✨ feat:처럼 gitmoji를 접두사로 붙이는 것은 선택 사항이며 허용됨.

---

## ✅ 브랜치 전략 & 릴리즈 흐름
1. **기능 개발은 feature 브랜치**(feature/login)에서 진행한다.
2. **작업 완료 후 PR을 통해 main 브랜치에 머지**한다.
3. **반드시 “Squash and Merge” 방식으로 머지**해야 한다.
    - 하나의 PR이 하나의 커밋으로 main 브랜치에 병합되므로 릴리즈 노트가 명확해진다.
4. 머지된 커밋에 대해 vX.Y.Z 형식의 **태그를 생성하고 푸시하면 자동 릴리즈**가 생성된다.

```
git tag v1.3.0
git push origin v1.3.0
```

---

## ✅ 버전 태그 규칙 ([Semantic Versioning](https://semver.org/lang/ko/))

태그는 반드시 다음 형식을 따른다:

```
v<메이저>.<마이너>.<패치>
```

|**버전**|**의미**|
|---|---|
|X Major|호환되지 않는 API 변경|
|Y Minor|호환되는 기능 추가|
|Z Patch|버그 수정, 호환성 유지|


---

## ✅ 자동 릴리즈 노트란?
- main 브랜치에 v1.2.3 형식의 태그가 푸시되면, GitHub Actions ([softprops/action-gh-release@v2](https://github.com/softprops/action-gh-release))가 실행되어 릴리즈를 생성한다.
- 릴리즈 노트는 **해당 태그 포함 커밋을 생성한 PR의 제목과 설명**을 기반으로 자동 생성된다.
- 따라서 **PR 제목을 규칙에 맞게 작성하는 것이 매우 중요**하다.
