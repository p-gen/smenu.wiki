## Lines presentation

The **`-l`** display the lines as is. The end-of-line characters, if any, are honored.

    smenu -l

This examples shows what happens in line mode:

![](images/ex-lines-pres1.png)

Now, this is what happens when the lines are tool long to fit in the terminal:

![](images/ex-lines-pres2.png)

    smenu -a s:1,b -l

The same with the arrows in bold
<span style="color:red">red</span> (**`-a`** option)

![](images/ex-lines-pres3.png)

And now, here's what happens when the cursor is moved to a hidden word.

This is a general concept: the arrows show that there are more words in
the direction they indicate.

![](images/ex-lines-pres4.png)
