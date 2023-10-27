*smenu* offers the possibility to make only certain words selectable or
not selectable.

This feature is based on what's called regular expressions, more
precisely, extended regular expressions.

Columns/Rows can also be made selectable/non selectable, see
`here <Filtering-columns-and-rows>`_ for some explanations.

The involved options are ``-i`` (**include**) and ``-e`` (**exclude**).

The included and or excluded words can be displayed using various
attributes.
In the following animations, the default ones are used (cyan for the
excluded word).

Some examples:

Makes only some words selectable (**include** them):

.. figure:: images/ex-in-ex1-sub.gif
   :alt: smenu -t -i "a.*e"

   ``smenu -t -i "a.*e"``

Makes only some words non selectable (**exclude** then):

.. figure:: images/ex-in-ex2-sub.gif
   :alt: smenu -t -e "a.*e"

   ``smenu -t -e "a.*e"``

**include** and **exclude** regular expressions can be provides at the
same time.
Note that once a word has been excluded, it cannot be made selectable again:

.. figure:: images/ex-in-ex3-sub.gif
   :alt: smenu -t -i a -e "a.*e"

   ``smenu -t -i a -e "a.*e"``

**include** and **exclude** options can appear more than once with a
cumulative effect:

.. figure:: images/ex-in-ex4-sub.gif
   :alt: smenu -t -i a -e "a.*e" -i e

   ``smenu -t -i a -e "a.*e" -i e``

.. figure:: images/ex-in-ex5-sub.gif
   :alt: smenu -t -e g -i "i|l" -e o

   ``smenu -t -e g -i "i|l" -e o``

