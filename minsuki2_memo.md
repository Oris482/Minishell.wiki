
# 2022.09.07

## minishell liner oflag

((echo)


"("
```
if (c == '\'' && (!*quote_flag					=> 처음 만난 작은 따옴표
					|| *quote_flag == QUOTE))	=> 닫힌 작은 따옴표
```
------------------------------------------------------------
```
v	  v
'hello'
```
------------------------------------------------------------
```
*quote_flag ^= QUOTE;							=> XOR 연산 1 0 = 1
															0 1 = 1
															1 1 = 0
															0 0 = 0
else if (c == '\"' && (!*quote_flag || *quote_flag == DQUOTE))
	*quote_flag ^= DQUOTE;

```


### basic case
- [x] `''`
- [x] `""`
- [x] `()`

### Not Close case

- []'(			Not Close

```
"''
'""
'('"				<- 이거 왜 결과가 다름...?짝수 번째마다 작동...

```

```
1. QUOTE 안에서는
	a. PARENTHESES_OPEN, PARENTHESES_CLOSE들은 문자로 취급
	b. DQUOTE는 문자로 취급
```


