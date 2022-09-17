
[junoh님-case](https://github.com/Oris482/Minishell/wiki/junoh님-case#junoh님-case)

# execve case

### 
```shell
a.out test/c.out 있을 때
a.out -> command not found
./a.out -> 정상 실행
b.out -> command not found
./b.out -> No such file or directory
test/c.out -> 정상 실행
```

### 디렉터리가 없을 때
```shell
bash-3.2$ /bin/df/ls
bash: /bin/df/ls: Not a directory
```

# export case
```shell
bash-3.2$ export -=3df
bash: export: -=: invalid option
export: usage: export [-nf] [name[=value] ...] or export -
```


# mypark님 케이스

```shell
echo a || (echo B && echo c | cat | cat -e) | cat && echo d
```
```shell
(cat < a && echo b ) > b
```
```shell
((echo B | echo F) && (echo G) > a) | echo I
```

```


## oflag case

### basic case
```bash
''
""
()
```

- []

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

```shell
bash: ((: ((((sleep 100)))): missing `)' (error token is "100))))")
bash-3.2$ ((((((sleep 100))))))
```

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

```
TEST=t  e  s  t
USER=u  s  e  r

"ab$TEST"'ddd'$USER
--------------------
"ab$TEST" -> " interpreter -> ab$ -> "option $ interpreter
--------------------
ab|t  e  s  t -> token_str : abt  e  s  t
--------------------
'ddd' -> ' interpreter -> ddd -> token_str : abt  e  s  tddd
---------------------
$USER -> no option $ interpreter
---------------------
u | s | e | r -> abt  e  s  tdddu | s | e | r""

$USER'ddd'"ab$TEST"
----------------------
u | s | e | r -> ""u | s | e | rdddabt  e  s  t

"" -> $ 해석할 때 옵션 달아서 넘기기 -> 하나의 노드만 반환됨
'' -> 그냥 안에 내용 현재 노드에 붙이기
$ -> 옵션 X -> 공백문자 기준으로 노드를 만들어서 연결리스트 만들기
         옵션 O -> 전체 내용을 하나의 노드로 만들

         나와서 반환 받은 노드의 내용을 현재 노드 내용 뒤에 붙이고
         반환 받은 노드가 연결리스트 일 경우
                현재 노드의 next를 백업 해 두고 반환 받은 노드의 next로 대체
                next가 널일 때 까지 땡긴다음 백업해둔 주소를 next에 넣는다
        반환 받은 노드가 단일 노드일 경우
                별 다른 작업을 하지 않는다
```
---
### *(wildcard) 해석
```
echo *
-> 해당 폴더 모든 파일 출력
echo *abc*
-> *abc* 텍스트 매칭되는 파일 출력
-> 매칭되는 파일 없을 때는 *abc* WORD 토큰으로 처리

echo ***
-> 매칭시에는 *로 처리

'/'의 경우 해당 토큰 str에 '*'이 있을 때만 압축해서 매칭 시도
```
---
### ~(tilde) 해석
```
bash-3.2$ echo ~
/Users/jaesjeon
bash-3.2$ echo ~/
/Users/jaesjeon/
bash-3.2$ echo ~////
/Users/jaesjeon////
bash-3.2$ echo ~////$USER
/Users/jaesjeon////jaesjeon
bash-3.2$ echo ~abc
~abc
bash-3.2$ echo abc~
abc~
bash-3.2$ echo $~
$~
bash-3.2$ echo ABC$~ABC
ABC$~ABC
```
- ~의 해석은 무조건 첫 글자로 와야하고, 뒤에 '\0' 문자나 '/' 문자의 경우에만 해석됨
- $뒤에 ~가 오는 경우 환경변수로 해석되지 않고 그대로 문자로 처리됨
---
### Parcing
```
bash-3.2$ export A=0
bash-3.2$ export A=123 | export A=345 && echo $A && echo $A
0
0
bash-3.2$ export A=123 | (export A=345 && echo $A && echo $A)
345
345
bash-3.2$ (export A=123 | export A=345) && echo $A && echo $A
0
0
```
---
### && CMD
```
bash-3.2$ < a && cat -e
abc
abc$
bash-3.2$ < a cat -e
aaaa$
```
&&와 ||는 따로 fork를 하지 않고 현재 쉘에서 명령어를 순서, 조건에 맞게 실행
위에서 && 이어줬음에도 cat이 
