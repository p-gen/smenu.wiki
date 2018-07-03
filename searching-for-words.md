## Search examples

Three different search methods are available:

1. By [prefix](prefix-search) (keys **`^`** or **`=`**)
2. By [substring](substring-search) (keys **`"`** or **`'`**)
3. By using a (so called) [fuzzy](fuzzy-search) method (keys **`*`** or **`~`**)

When searching The following special keys are available:

* **`ESC`**/**`Enter`**
  returns to navigation mode.
* **`n`**/**`N`**
  goes to the next and previous matching word.
* **`/`** is assigned to the fuzzy search method by default.

After pressing one of the search keys, the appearance of the cursor changes.
Note that in these screenshots, the default colors and attributes are
the default ones.

By example, if we have the following window on the terminal:

![](images/ex-search0.png)

pressing **`/`** displays something like the following image:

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
