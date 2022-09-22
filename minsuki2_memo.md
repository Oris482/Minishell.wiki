# 2022.09.22

### interpreter 조건문 추가
```
$> export test=" ft*"		=> NOT_SPERATE	...[1]
$> export test=" ft*  "		=> SPERATE		...[2]

[1]
$> $test
[ft_command] [ft_environ] ... [ft_debug]

[2]
$> $test
[ft_command] [ft_environ] ... [ft_debug] []
: 빈 노드를 하나 만듦 ;;
```
(결론) SPERATE && *cur_str 조건문 필요함

### wildcard_tranlator 따로 필요
: SPERATE && *cur_str 조건문을 추가해서 발생하는 문제

```
$> export test="  a*  ! ft  "		=> SPERATE		...[1]
$> export test="  a*  ! ft"		=> NOT_SPERATE		...[2]


[1] SPERATE
$> $test*
[a.out] [about_readline] ... [ascii_art] ! [ft_command] [ft_environ] ... [ft_debug]
: 마지막에 잘 붙어서 나옴

[2] NOT_SPERATE
$> $test*
a**		! ft
$> $test/
a*/		! ft
: 안 땡겨져서 붙어서 나옴
```
```c
static t_lx_token	*_interpreter(t_lx_token *cur_token)
{
	...
		if (cur_token->next)
			interpret_wildcard_token(&cur_token);
	...
	return (cur_token);
}
```






# liner
[2022.09.07](https://www.notion.so/2022-09-07-8015168806f944239811fae3ed2825e8)