## 1주차(Week 34)
### 2022.08.21 (SUN)


### 2022.08.17 (WED)
1. 필로 평가 받기(jaesjeon)
2. 피어 세션
3. 미니쉘 구조 관련 회의
> 1. 허용함수
>     1. 파이프 -> chanhpar님 특강 들음
>     2. 기타 등등 
[#3](https://github.com/Oris482/Minishell/issues/3)
> 2. ‘ “
> 3. Echo
> 4. Cd
> 5. Pwd
> 6. Export
> 7. Unset
> 8. Env
> 9. Exit
> 10. < >
> 11. << >>
> 12. |
> 13. Environment variables
> 14. $?
> 15. Ctr-C ctr-D ctr-\
> 16. —bonus—
> 17. &&, ||
> 18. ( )
> 19. wildcard

HereDoc이 실행되면 이전에 출력해야될 내용을 참다가(ls같은거) 뒤에 HereDoc까지 끝나야 출력을 해줌

(<< "eof" cat > test -e > test2 && echo abc) | ls && echo abc | << "abc" cat > test3 -e


### 2022.08.16 (TUE)
1. 깃 파기
2. 프롬프트 예제
3. 허용 함수 및 쉘 예제 보기
> a. 명령어 옵션 체크

> b. add_history 예제

> c. 파싱 트리 구조 관련 얘기 들음(mypark님)