## Stuff I have googled (or will google) many times

General: https://devhints.io/

### Awk
* Change separator `echo '123;456' | awk -F';' '{print $2}'`
* Specify row `echo '123\n456' | awk 'NR==1 {print}'`
* Deduplicate lines a file `awk '!seen[$0]++' my_file`
* Open zipped file `awk 'NR==1' <(gzip -dc some_file.csv.gz)`
  * https://stackoverflow.com/questions/13137501/how-to-use-awk-for-a-compressed-file

### Bash
* https://devhints.io/bash
* Is a variable defined or empty `""`?
  * `if [ -z "$1" ]; then echo "Is empty"; else echo "not empty"; fi`
  * https://stackoverflow.com/questions/228544/how-to-tell-if-a-string-is-not-defined-in-a-bash-shell-script
* Is a variable defined and not empty?
  * ```
    if [ -z ${var+x} ]; then echo "var is unset"; else echo "var is set to '$var'"; fi
    ```
  * https://stackoverflow.com/questions/3601515/how-to-check-if-a-variable-is-set-in-bash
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
* `set -euxo pipefail`
  * `e` exit immediately
  * `u` unbound variable
  * `x` print all commands to terminal
  * `o pipefail` if one command errors, return that error code no matter what
  * https://gist.github.com/mohanpedala/1e2ff5661761d3abd0385e8223e16425
* On failure, run a command `echo $qwe || echo 'that failed'`
* On success, run a command `echo 123 && echo 'that worked'`
* First x rows `head -n 3`
  * On error when piping, `echo 123 |& head -n 1`
  * https://stackoverflow.com/questions/29693193/pipe-compiler-output-into-head
* `unzip` to unzip files
* Move every file up one dir `mv some-dir/* .`
  * https://unix.stackexchange.com/questions/19344/move-folder-content-up-one-level
* Redirect stdout `[cmd] 1> [file]` where file might be `/dev/null`
* '' stderr `[cmd] 2> [file]`
* '' everything `[cmd] &> [file]`

### DOT Diagrams
* Via the cli `dot -Tpng /tmp/plot.dot > /tmp/plot.png`
* ```
  import graphviz
  dot = graphviz.Digraph(comment='An example')
  dot.node('A', 'Start')
  dot.node('B', 'Middle')
  dot.node('C', 'End')
  dot.edges(['AB', 'AC'])
  dot.edge('B', 'C', constraint='false')
  # Print config
  print(dot.source)
  # Write and open file
  dot.render('/tmp/ex_dot.gv', view=True)
  ```
* ```
  digraph D {
    A [shape=diamond]
    B [shape=box]
    C [shape=circle]
    A -> B [style=dashed, color=grey]
    A -> C [color="black:invis:black"]
    A -> D [penwidth=5, arrowhead=none]
  }
  ```
  * https://renenyffenegger.ch/notes/tools/Graphviz/examples/index

### Find
* https://devhints.io/find

### Grep
* https://devhints.io/grep

### Makefile
* Functions
  ```
  reverse = $(2) $(1)
  foo = $(call reverse,a,b)
  ```
  * https://www.gnu.org/software/make/manual/html_node/Call-Function.html#Call-Function

### Python
* Every nth item in a loop
  ```
  for n in range(0, 100):
      if n % 10 == 0:
          print(n)
  ```
  * https://stackoverflow.com/questions/21879424/do-something-every-n-iterations-without-using-counter-variable

### Other
* Convert PDF to PNG `pdftoppm ./my_pdf.pdf ./my_image -png`
  * https://askubuntu.com/questions/50170/how-to-convert-pdf-to-image

### Sed
* https://devhints.io/sed

### SQL
* Compare two tables
  ```sql
  (
    select * from `staging`.rlb.123
    except distinct
    select * from `staging`.rlb.456
  )
  union all
  (
    select * from `staging`.rlb.456
    except distinct
    select * from `staging`.rlb.123
  )
  limit 10
  ```
### SQL BQ
* ```sql
  with
  l as (
    select
      x as data
    , farm_fingerprint(format("%t", x)) as h
    from `staging`.stg.123 as x
  )
  , r as (
    select
        x as data
      , farm_fingerprint(format("%t", x)) as h
    from `staging`.rlb.123 as x
  )
  select case when l.h is null then "new on right" else "new on left" end as rec_diff
  from l
  full join r
    on l.h = r.h
  where
    l.h is null
    or
    r.h is null
  limit 10
  ```
* List tables in schema
  ```sql
  select * from `project`.schema_not_dataset.__TABLES__ ;
  ```


### Vim
* https://devhints.io/vim
* Macros
  ```
  # Record
  q[key_to_map][commands]q
  q w yiw q
  # Use
  @w
  ```
  * https://www.redhat.com/sysadmin/use-vim-macros
* Find next, or prior, occurence of a char
  ```
  # For next
  f[char]
  # For prior
  F[char]
  # For the next 'a'
  fa
  ```
  * https://unix.stackexchange.com/questions/21185/jump-to-specific-character-in-a-line-in-vi/21186
* Swap single for double quotes: `cs'"`
  * https://github.com/tpope/vim-surround

### Yamllint
* Disable long lines `# yamllint disable-line rule:line-length`
  * https://yamllint.readthedocs.io/en/stable/disable_with_comments.html#disabling-checks-for-a-specific-line
