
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
: 1번 오류 -> ' 가 닫히지 않았는데 EOF가 와서 뜨는 오류
  2번 오류 -> 명령어에 EOF가 들어와서 뜨는 오류