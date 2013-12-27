## Details/summary
**Problem:**
* The height of a details/summary element pair is equal to the height of the summary element only when the details element is collapsed.
    * The details/summary element must be expanded before its height can be calculated.
* Setting an equal height on a collapsed element makes it take up the space it would take up while expanded even though it is collapsed.
    * The equal height should only apply when at least one more details/summary element pair is expanded on the same baseline.

**Temporarily expanding a detail/summary element pair:**
```JavaScript
elm.setAttribute("open", "open")
elm.offsetHeight
elm.removeAttribute("open")
```