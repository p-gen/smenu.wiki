Normally, words coming from stdin or a file are displayed as is.

When this is not desired *smenu* offers the option to alter them
with the **`-S`**, **`-I`** or **-`E`** command line options.

In the following examples only the unconditional substitution option
(**`-S`**) will be used.

Two general possibilities are offered:

* A destructive one: if an altered word is selected, then this modified
  form will be selected, This is the default.
* A non destructive one: in this case, the altered form will only be
  used for display and if selected, the original word will be put in the
  selection instead.

The non destructive one must be explicitly specified by adding the **`v`**
toggle to one of the above options. **`v`** stands for **v**irtual.

Here are some example showing the difference:

Normal substitution of `a` by `#`:

![](images/ex-subst1.png)

Substitution using the **`v`** toggle, note the resulting value of the
`R` variable in the following example.

![](images/ex-subst1-v.png)

The **`v`** toggle need to only appear once in the suite of substitutions
and impacts all the substitution:

![](images/ex-subst2-v.png)

![](images/ex-subst2-v2.png)

The **`g`** toggle is similar to the one used in `sed`, it means
**g**lobal and alters all the instances found in the word and not only
the first one. This gives:

![](images/ex-subst1-g.png)

The **`i`** toggle means **i**gnore case:

![](images/ex-subst1-i.png)

All the toggles can be combined, here is an example with **`gvi`**:

![](images/ex-subst1-gvi.png)

The **`s`** toggle means **s**ingle and is a little more complicated
to understand. Its objective is to only allow one modification in words
even if another substitution is requested:

Without:

![](images/ex-subst2.png)

With:

![](images/ex-subst2-s.png)

Another example:

![](images/ex-subst3-s.png)
