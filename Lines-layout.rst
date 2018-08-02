The ``-l`` display the lines as is. The end-of-line characters, if any, are honored.

This examples shows what happens in line mode:

.. figure:: images/ex-lines-pres1.png
  :alt: smenu -l

  ``smenu -l``

Now, this is what happens when the lines are tool long to fit in the terminal:

.. figure:: images/ex-lines-pres2.png
  :alt: smenu -l

  ``smenu -l``


The same with the arrows in bold red (``-a`` option)

.. figure:: images/ex-lines-pres3.png
   :alt: smenu -a s:1,b -l

   ``smenu -a s:1,b -l``

And now, here's what happens when the cursor is moved to a hidden word.

This is a general concept: the arrows show that there are more words in
the direction they indicate.

.. figure:: images/ex-lines-pres4.png
   :alt: smenu -l
