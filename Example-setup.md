The functionality in Views Menu Support may seem very abstract, so here's an example of what you can do:

1. Add a new content type called 'Sidebar message'. Add an integer field with the Menu Item Reference Widget.
2. Build a Views block which lists 'Sidebar message' content. Add the 'MLID filtering' filter for your integer field, selecting 'Is in currently active menu item'.
3. Place the Views block in a sidebar.

On each page all 'Sidebar messages' matching the active menu item will be displayed.

#### More!

4. Add another integer field with the Menu Item Reference Widget, called 'Show below these pages', to your 'Sidebar messages' content type.
5. Edit the view and add another filter group (with an OR condition). Add an MLID filter for the new field, selecting 'Is in trail, excluding current page'.

On each page, all 'Sidebar messages' matching the active menu item (with the first field) OR any parent menu item (with the second field) will be displayed.