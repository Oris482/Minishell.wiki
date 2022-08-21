
### quote case

```bash
'ls
echo abc
'
```
: (쌍)따옴표는 개행을 포함해서 하나의 WORD로 처리


### parentheses case
```
(ls
ls
ls
)
```
: 괄호는 개행을 ;로 대체해서 처리

---
### EOF
```
bash-3.2$ 'abc
> bash: unexpected EOF while looking for matching `''
bash: syntax error: unexpected end of file
bash-3.2$ echo $?
258
```
- 1번 오류 -> ' 가 닫히지 않았는데 EOF가 와서 뜨는 오류
- 2번 오류 -> 명령어에 EOF가 들어와서 뜨는 오류

---
### Add_history
```bash-3.2$ '
> ls
> ls
> ls
> '
bash:
ls
ls
ls
: command not found
bash-3.2$ '
ls
ls
ls
'

bash-3.2$ (
> ls
> ls
> ls
> )
Desktop		Documents	Downloads	Library		Movies		goinfre
Desktop		Documents	Downloads	Library		Movies		goinfre
Desktop		Documents	Downloads	Library		Movies		goinfre
bash-3.2$ ( ls; ls; ls; )
```
- (쌍)따옴표는 히스토리에 개행 그대로 들어가는데 
- 괄호는 
- 1) 앞에 WORD가 있을 때 -> ;로 변환
- 2) 앞에 WORD가 없을 때 -> 공백으로 변환(필수는 아닌 듯)

---
### env($) 해석
```
bash-3.2$ export TEST="ho    -n     abc    |    ls"
bash-3.2$ echo $TEST
ho -n abc | ls
bash-3.2$ ec$TEST
abc | lsbash-3.2$
```
- 환경변수($)해석은 모두 WORD 토큰으로 처리한다.(SPACE OR NEWLINE 기준)