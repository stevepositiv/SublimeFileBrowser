PR fuzzy-filter-freeze (large trees).md

Hi, what do you think about this one?

I like

Best Regards,
Steve


---

```
Small UX change for fuzzy filtering large trees

This adds a small delay before fuzzy filtering into subfolders, to keep
the walk from freezing the UI immediately and without notice. Filtering
the current view stays immediate.

- Debounce: Only start the subfolder search once typing paused for
  200 ms. An input counter is used to drop a pending search on newer
  input (and on done or cancel). This avoids freezing the UI before the
  user has finished typing.

- Status message: Announce a pending subfolder search, so the user
  knows why the UI is about to block.

NOTES:
In normal use, e.g. searches within project folders, the UI blocking
isn't really an issue. This helps with funny ideas like trying a search
from C:\ on Windows.

Still, sending a message before the UI might get blocked seemed like a
worthwhile addition.

The input counter as well seemed like something we might want to have,
e.g. if we ever want to move the subfolder walk to a background thread,
the counter could also be used to cancel it.
```

