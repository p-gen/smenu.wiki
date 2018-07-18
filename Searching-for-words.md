## Search methods

Three different search methods are available:

1. By [prefix](Prefix-search) (keys **`^`** or **`=`**)
2. By [substring](Substring-search) (keys **`"`** or **`'`**)
3. By using a (so called) [fuzzy](Fuzzy-search) method (keys **`*`** or **`~`**)

The **`/`** key is assigned to the fuzzy search method by default.

When searching The following special keys are available:

* The **`Esc`**/**`Enter`** keys return to navigation mode. **`Esc`**
  also aborts the search and clears the pattern.
* The **`Home`**/**`End`** keys restrict the search to words 
  [starting or ending](Words-starting-or-ending-with-pattern)
  with the pattern.

After pressing one of the search keys, the appearance of the cursor changes.
Note that in these screenshots, the default colors and attributes are
the default ones.

After pressing **`Enter`**, the **`n`** and **`N`** keys move the
cursor to the next (previous) matching word.

By example, if we have the following window on the terminal:

![](images/ex-search0.png)

Pressing **`/`** displays something like the following image:

![](images/ex-search1.png)

After having hit **`l`** and **`e`**, the terminal shows:

![](images/ex-search2.png)

**`Enter`** terminates the search session:

![](images/ex-search3.png)

Pressing **`n`** moves the cursor to the next matching word:

![](images/ex-search4.png)

Pressing **`Esc`** cleans the search buffer and returns to navivation mode:

![](images/ex-search5.png)

----

The following animation summarizes these steps:

![](images/ex-search-sub.gif)
