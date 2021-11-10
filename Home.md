## Stuff I have googled (or will google) many times

### Bash
* Is a variable defined?
  * `if [ -z "$1" ]; then echo "Is empty"; else echo "not empty"; fi`
  * https://stackoverflow.com/questions/228544/how-to-tell-if-a-string-is-not-defined-in-a-bash-shell-script
* Loop over a range
  * `for x in $(seq 1 24); do echo $x; done`
  * https://stackoverflow.com/questions/169511/how-do-i-iterate-over-a-range-of-numbers-defined-by-variables-in-bash
* Or conditions
  * ```
    x="123"
    if [ "$x" = "456" ] || [ "$x" = "789" ]; then
      echo "Found a match"
    else
      echo "No match"
    fi
    ```

### Makefile
* Functions
  ```
  reverse = $(2) $(1)
  foo = $(call reverse,a,b)
  ```
  * https://www.gnu.org/software/make/manual/html_node/Call-Function.html#Call-Function

### Vim
* Macros
  ```
  # Record
  q[key_to_map][commands]q
  q w yiw q
  # Use
  @w
  ```
  * https://www.redhat.com/sysadmin/use-vim-macros

### Yamllint
* Disable long lines `# yamllint disable-line rule:line-length`
  * https://yamllint.readthedocs.io/en/stable/disable_with_comments.html#disabling-checks-for-a-specific-line
