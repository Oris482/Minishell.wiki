## 3주차(Week 36)

### 20222.08.30

## 에러 해결 부분 회의 필요
- [ ] get_files_cur_pwd 함수 개수 0일 때 에러처리
- [ ] recursive_find_files files == NULL이면 return ;
- [ ] Makefile lldb cp 부분 추가
- [ ] ./*/ 앞부분 경로 들어왔을 시 대응 필요
- [ ] 경로 바뀌었을 때 받을 수 있도록 해야 함. 지금은 현재 경로 내에 있는 것만?
- [ ] ft_split `test*/` 예제 처리 ⇒ idx가 1까지만 증가해야 함
- [ ] ft_strcnt cnt_flag 필요
- [ ] wildcard 없으면 splited 안해도?



### 2022.08.29
- wildcard translator 제작 완료

< yasjeon 할일 >

:heavy_check_mark: 재귀 함수 md -> c언어 만들기 

:heavy_check_mark: ft_strjoin 만들기 

minuski2 할일

:heavy_check_mark: is_matching_file wildcard_flag 만들기

:heavy_check_mark: 파일 하나로 합치기 



### 2022.08.28
```

Function name : wildcard_translator
Return value   : void
Action		  : cur를 가지고 들어가서 해석한 값으로 바꾸고 맨 뒤로 땡겨줘야 됨
Arguments	  : t_lx_token **cur, 

example : **///***/*** <- token_str


1. char	*_compress_wildcard(t_lx_token *cur)
	1-1. '/' 압축
	return : char *압축된 문자열 -> "*/*/*"

2. split by '/'
	*/, */, *

3. 목표 계층 설정 : target_level
	* 갯수 세기 - 1 -> 2

4. pwd 설정

head 세팅

5. 재귀 함수 시작
	Return value   : void
	Action		  : 파일 경로/이름 연결리스트 만들어 줌
	Arguments	  : t_lx_token **cur, const int target_level, int cur_level, char *pwd
	재귀 탈출 조건 : cur_level == target_level(노드 생성) || cur_level < target_level && get_files_cur_pwd의 return이 NULL(생성 X)

	prev -> cur(token : **/**/**/**)
                interp : lexer.c
	 
	head(lexer.c) -> next(liner.c) -> ...

	ft_strchr("/") : -> dir_flag

	t_file	*get_files_cur_pwd(const char *cur_pwd, int dir_flag) : cur_pwd 파일/디렉토리 받아오기

	int is_matching_file(char *input, t_file  * const files, int dir_flag) : cur_pwd 파일/디렉토리에서 text matching 되는 애들 t_file의 플래그 켜주기 
		Arguments : input(*, */, word 가능), files

	---------------------------------------------
	/lexer/ 
	ㄴlexer.c
	ㄴliner.c
        ㄴtest_dir/
	    ㄴnice.c
	    ㄴpipe.c
	ㄴmore_dir/
	    ㄴmore_nice.c
	    ㄴmore_pipe.c
        ㄴabc_dir
	    ㄴabc_nice.c
	    ㄴabc_pipe.c
        ㄴempty_dir/
	---------------------------------------------
	재귀 시작
	input : */*/*
	pwd : /lexer
	target_level : 2
	cur_level : 0
	----------------------------------------------
	1회차
	pwd : /lexer
	files-1 : /lexer/test_dir 
	files-2 : /lexer/empty_dir
	target_level : 2
	cur_level : 0
	----------------------------------------------
	1-1회차
	pwd : /lexer/test_dir
	files-1 : /lexer/test_dir/more_dir
	target_level : 2
	cur_level : 1
	----------------------------------------------
	1-1-1회차
	pwd : /lexer/test_dir/more_dir
	files-1 : more_nice.c
	files-2 : more_pipe.c
	target_level : 2
	cur_level : 2 -> 79 line
	----------------------------------------------

	files = *get_files_cur_pwd(const char *cur_pwd, int dir_flag)
	if (cur_level == target_level)
	{
		while (files)
			if (token_str != NULL)
					cur_node 수정
			else
			{	
				------------------------------ 별도 함수
				cur_node->next 에 malloc
				cur_node->next 작성
                cur_node->interpret_symbol 작성
				cur_node->interpreted_str 작성
				------------------------------
				cur_node = cur_node->next
			}
        return ;
	}
	else -> dir_flag = TRUE
	{
		if (files == NULL)
			return ;
		else
		{
			while (files->n)
			{
				pwd 재설정
				재귀 함수 호출(cur_level++, 바뀐 pwd)
			}
		}
		return ;
		// return 전에 pwd free
	}
	

//6. 재귀에서 던져준 연결리스트 head의 interpreted_str, next를 cur에 입혀주고 head는 free
6. cur 이중포인터로 넘겨서 해결

//7. cur를 next가 NULL일 때 까지 맨 뒤로 땡김

```
yasjeon 할일
- [ ] 재귀 함수 md -> c언어 만들기 
- [ ] ft_strjoin 만들기 

minuski2 할일
- [ ] is_matching_file wildcard_flag 만들기
- [ ] 파일 하나로 합치기 

## 2주차(Week 35)
### 2022.08.27
```
			  d
working : [0][1][2][3]    [1] : test_dir/
			  |     d          [0]   [1]   [2]    [3]           [4]
			 [0][1][2][3][4]  a.out hello nice/ what.txt       test/
			        |
			       [0][1][2]			hello.c good.js lsl.a    who.c 

working : [0][1][2][3]    [1] : test_dir/
			  |     d          [0]   [1]
			 [0]       [1]    nice/ test/
			  |         |
			 [0][1][2] [0]			hello.c good.js lsl.a
files[0] --- files[2]

files[1] --- files
files->n

t_lx_token *node
```
### 2022.08.26
```
/*
             v
input : hello*		< 39 line
                v
name  : hello123

             v
input : hello*			<< 41 line
             v
name  : hello

              v
input : hello*abc		<< 42 line

              v
name  : hello123abc		<< 43 line

*/
```

### 2022.08.25 (THU)
1. lexer norm 정리
2. 허용함수 래핑 완료
3. 파서 구현 시작
4. 해당 디렉토리 가져오기 함수
<img width="516" alt="image" src="https://user-images.githubusercontent.com/60354633/186616225-fb53d625-da30-4227-b3b1-5bae7b94df79.png">

define 되어있어서 `struct dirent`에서 가져오기 확인해서 사용

### 2022.08.24 (WEN)
1. 인터프리터 완성
<img width="600" alt="image" src="https://user-images.githubusercontent.com/60038526/186556746-45313167-ba0f-4ca4-b626-22ef8e1db733.jpg">

2. 라이너-렉서-인터프리터 최종 동작  확인
3. 파서 구현 시작 - 미뤄짐

### 2022.08.23 (TUE)
1. 라이너 구현한 내용 코드 리뷰
2. 라이너에 맞춰서 렉서 변경
3. '' "" $ 해석 및 노드 분리 로직 작성
4. 해석 함수 작성 시작

## 1주차(Week 34)
### 2022.08.21 (SUN)
1. 렉서 플로우 차트 제작
2. 함수 네이밍
3. 코드 구현 시작
- 오늘의 할일
1. 따옴표, 괄호 안닫혔을 때 어떻게 계속 받도록 할 것인가?
2. 따옴표, 괄호로 받는 토큰은 어떤식으로 파서에 던져 주는 것이 좋을까?
3. 괄호+개행과 세미콜론의 차이
4. 렉서 기능 추가 필요한 것들
 a. << >> && || 합치기
 b. << 뒤에 WORD의 interpreted_str 값 수정
 c. 괄호 문법 오류 <- ) 먼저 나오는거 렉서단에서 우선적으로 오류 출력할 수 있도록 처리 
 d. 따옴표나 괄호때문에 개행 포함된 친구들 하나의 토큰으로 합치기
5. readline에서 개행 문제 -> readline 끝날 때 마다 뉴라인 문자 추가
6. add_history 가공 문제 -> lexer 들어가기 전에 완전한 문장(따옴표, 괄호 닫힘)을 만들어서 add_history 및 lexer에 넘김

해석기(따옴표, 달러) 케이스
1. 오직 달러 : 개행 혹은 뉴라인 기준 모두 WORD(개행, 뉴라인 삭제)
2. 쌍따옴표 : 전체 덩어리를 하나의 WORD로(달러 해석 -> 개행, 뉴라인 유지)
3. 따옴표 : 그대로 한 덩어리를 WORD로(해석 X)

* '\\', ';' WORD로 받으면 됨


### 2022.08.19 (FRI)
1. 렉서 토큰, 구조체 정의
2. 파서 트리 구조 정리(연결리스트 + 이진 트리)
3. 서브쉘 특이사항 공부
4. 렉서 헤더 작성
<img width="600" alt="image" src="https://user-images.githubusercontent.com/60038526/185610825-5f094128-b50e-4955-94c9-b9bc37d73bab.png">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/60038526/185611620-81973377-1c59-49b2-b97e-6acadce60263.jpg">

<img width="600" alt="image" src="https://user-images.githubusercontent.com/60038526/185614539-1876cfef-2d00-4ea3-a44b-966d76319578.jpg">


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