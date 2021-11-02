### Architecture Pattern
- Clean Architecture
- Repository Pattern
- MVVM Pattern

### Git([Angular](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#type))
```
build: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
ci: Changes to our CI configuration files and scripts (examples: CircleCi, SauceLabs)
docs: Documentation only changes
feat: A new feature
fix: A bug fix
refactor: A code change that neither fixes a bug nor adds a feature
test: Adding missing tests or correcting existing tests
```

### Resource
strings.xml - 단어  
colors.xml - 팔레트(ex. green, red ...)  
dimens.xml - [where]\_[description]\_[what] (ex. main_contentTitle_paddingTop)  

### Code
View ID - [viewType]\_[where]\_[description]

### Git Workflow
main
develop
feat/xxx

feat/xxx -> develop (rebase)
develop -> main (merge)

### Review
리뷰어 assign (월 - 동현, 화 - 규훤, 수 - 준원, 목 - 정헌)
리뷰어 역할(CI 전): 빌드 정상적으로 되는지 확인 및 merge
리뷰어 역할(CI 후): 로직 상의 오류 / convention 확인
