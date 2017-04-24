# Welcome to the Libft wiki

This wiki is here to document all my personal functions. If you actually want documentation for the other functions, please, refer to the [project instructions](https://github.com/R4meau/libft/blob/master/libft.en.pdf).

## TOC

* [ft_capitalize](#ft_capitalize)
* [ft_countwords](#ft_countwords)
* [ft_islower](#ft_islower)
* [ft_isupper](#ft_isupper)
* [ft_strndup](#ft_strndup)
* [ft_lst_reverse](#ft_lst_reverse)
* [ft_realloc](#ft_realloc)
* [ft_strjoinch](#ft_strjoinch)
* [ft_strnchr](#ft_strnchr)
* [ft_copyuntil](#ft_copyuntil)
* [ft_strstartswith](#ft_strstartswith)
* [ft_intlen](#ft_intlen)
* [ft_strendswith](#ft_strendswith)
* [ft_pathjoin](#ft_pathjoin)
* [ft_lstaddback](#ft_lstaddback)

## ft_capitalize

`char  *ft_capitalize(char *s)`

Description | Param. #1 | Return Value
:-----------: | :-----------: | :-----------:
Capitalizes the first letter of every word in a string	| The string to capitalize		| The new string with capitalized words 

## ft_countwords

`int  ft_countwords(char const *str, char c)`

Description | Param. #1 | Param. #2 | Return Value
:-----------: | :-----------: | :-----------: | :-----------:
Counts the amount of words separated by a specific delimiter in a string | The string in which to operate | The delimiter | The amount of words found

## ft_islower

`int  ft_islower(int c)`

Description | Param. #1 | Return Value
:-----------: | :-----------: | :-----------:
Tests for a lowercase character | The character to test | 0 if the character tests false and 1 if the character tests true

## ft_isupper

`int ft_isupper(int c)`

Description | Param. #1 | Return Value
:-----------: | :-----------: | :-----------:
Tests for an uppercase character | The character to test | 0 if the character tests false and 1 if the character tests true

## ft_strndup

`char  *ft_strndup(const char *s1, size_t n)`

Description | Param. #1 | Param. #2 | Return Value
:-----------: | :-----------: | :-----------: | :-----------:
Allocates a specific amount of memory to copy a string | The string on which to operate | The maximum amount of characters to copy from the string | A pointer to the new string

## ft_lst_reverse

`t_list  *ft_lst_reverse(t_list *alst)`

Description | Param. #1 | Return Value
:-----------: | :-----------: | :-----------:
Reverses a linked list | The list on which to operate | The new, reversed list

## ft_realloc

`void  *ft_realloc(void *ptr, size_t size)`

Description | Param. #1 | Param. #2 | Return Value
:-----------: | :-----------: | :-----------: | :-----------:
Allocates a new amount of memory for a string | The string on which to operate | The maximum amount of memory to allocate | The new string

## ft_strjoinch

`char  *ft_strjoinch(char const *s1, char c)`

Description | Param. #1 | Param. #2 | Return Value
:-----------: | :-----------: | :-----------: | :-----------:
Allocates enough memory to concatenate a string and a character | The string on which to operate | The character to append | The new string

## ft_strnchr

`char  *ft_strnchr(char *s, char c, int offset)`

Description | Param. #1 | Param. #2 | Param. #3 | Return Value
:-----------: | :-----------: | :-----------: | :-----------: | :-----------:
Locates the first occurrence of a character in a string | The string on which to operate | The character to find | A number by witch to offset the returned pointer | A pointer to the located character + the offset. Or NULL if the character does not appear in the string

## ft_copyuntil

`int  ft_copyuntil(char **dst, char *src, char c)`

Description | Param. #1 | Param. #2 | Param. #3 | Return Value
:-----------: | :-----------: | :-----------: | :-----------: | :-----------:
Copies from one string to another one until it finds a specific character | The address of the destination string | The source string | The character to stop at | The position at which it found the character

## ft_strstartswith

`int  ft_strstartswith(char *s1, char *s2)`

Description | Param. #1 | Param. #2 | Return Value
:-----------: | :-----------: | :-----------: | :-----------:
Checks if `s1` starts with `s2` | The string to search in | The string to search for | 1 if `s1` starts with `s2`, 0 if not

## ft_intlen

`int  ft_intlen(int num)`

Description | Param. #1 | Return Value
:-----------: | :-----------: | :-----------:
Calculates the length `num` | The target integer | An integer between 1 and 10 (Maximum possible length of an int)

## ft_strendswith

`int  ft_strendswith(char *s1, char *s2)`

Description | Param. #1 | Param. #2 | Return Value
:-----------: | :-----------: | :-----------: | :-----------:
Checks if `s1` ends with `s2` | The string to search in | The string to search for | 1 if `s1` ends with `s2`, 0 if not

## ft_pathjoin

`char  *ft_pathjoin(char *p1, char *p2)`

Description | Param. #1 | Param. #2 | Return Value
:-----------: | :-----------: | :-----------: | :-----------:
Appends the path `s2` to the path `s1` by making sure `s1` didn't already have a '/' at the end | The path to append to | The path to append | The resulting path from joining `s2` to `s1`

## ft_lstaddback

`void  ft_lstaddback(t_list **alst, t_list *new)`

Description | Param. #1 | Param. #2 | Return Value
:-----------: | :-----------: | :-----------: | :-----------:
Adds the list `new` at the end of the list `alst` | The address of the list to add to | The list to add | N/A