## Intro
There are few examples below that show how bap can find bugs in real applications.
And it's always great to find a bug and to prove its existence by analyzing a real
code.
Let's take a look at the plain old `echo` statically built from the coreutils sources.

### Null pointer dereference
Launch bap as following:

    bap x86_64-echo --recipe=av-rule-174

We have an incident at the address 0x404817 that corresponds to the next source code:

```
// coreutils/lib/localcharset.c
const char * locale_charset (void) {
  for (aliases = get_charset_aliases ();
       *aliases != '\0';
       aliases += strlen (aliases) + 1, aliases += strlen (aliases) + 1)
  ...

```
The pointer returned by `get_charset_aliases` is dereferenced without
any checks. We need to take a look at this function and prove if there is a path
between null pointer definition and returning from the function.
And in the code we can find the following:
```
// coreutils/lib/localcharset.c
static const char * get_charset_aliases (void)
{
  const char *cp;
  ...

  if (file_name == NULL)
        cp = "";
  ....

  return cp;
}

```
Such path exists indeed, we found a real bug!

### Recursive call
Launch bap as following:

      bap x86_64-echo --recipe=jpl-rule-4

Recursive call found: function `quotearg_buffer_restyled`.
And it's true:

```
// coreutils/lib/quotearg.c
static size_t
quotearg_buffer_restyled (char *buffer, ...) 
{
  ...

  return quotearg_buffer_restyled (buffer, ...);
}
```


### Unused return value
Launch bap as following:

      bap x86_64-echo --recipe=jpl-rule-14

And we got few similar results, let's peek just one:
`printf` called at 0x401728.
```
// coreutils/src/echo.c
void
usage (int status)
{
  if (status != EXIT_SUCCESS)
    emit_try_help ();
  else
    {
      printf( ...
    ...
```
It's not checked how many characters were actually written. Although it's not a real bug, still this example shows that bap can find such calls.
