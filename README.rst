PushFeedback for Sphinx
=======================

``sphinx-pushfeedback`` adds a **Send feedback** button to your Sphinx HTML
pages. Readers can rate a page, describe a problem, and attach an annotated
screenshot without leaving your documentation.

.. image:: https://raw.githubusercontent.com/TechDocsStudio/sphinx-pushfeedback/master/.github/images/pushfeedback-sphinx.png
   :alt: A documentation page with a vertical Feedback tab on the right edge.
   :target: https://docs.pushfeedback.com/installation/sphinx

Quick start
-----------

#. `Create a PushFeedback project <https://docs.pushfeedback.com/#2-create-a-project>`_
   for the exact domain where you publish your docs, such as ``docs.example.com``.
   Copy the project ID from the code snippet.

#. Install the extension in the Python environment you use to build your docs.

   .. code-block:: bash

      python -m pip install sphinx-pushfeedback

#. In ``conf.py``, add the following lines after your existing ``extensions`` list.
   If your file has no such list, define ``extensions = []`` first.
   Replace ``YOUR_PROJECT_ID`` with the ID you copied.

   .. code-block:: python

      extensions.append("sphinx_pushfeedback")
      pushfeedback_project = "YOUR_PROJECT_ID"

#. Build the HTML from the directory that contains ``conf.py``.

   .. code-block:: bash

      python -m sphinx -b html . _build/html

   Open ``_build/html/index.html`` in a browser. Click **Send feedback** in the
   bottom-right corner to open the feedback form.

Customize the widget
--------------------

To show the vertical **Feedback** tab on the right, as in the screenshot,
add these settings to ``conf.py`` and rebuild your docs.

.. code-block:: python

   pushfeedback_button_position = "center-right"
   pushfeedback_feedback_button_text = "Feedback"

See the `Sphinx integration guide <https://docs.pushfeedback.com/installation/sphinx>`_
for more configuration examples.

License
-------

Copyright (c) 2023 PushFeedback.com. Licensed under the
`MIT License <https://github.com/TechDocsStudio/sphinx-pushfeedback/blob/master/LICENSE.md>`_.
