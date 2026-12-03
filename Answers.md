## 1. Selector Definitions & Differences

- **Element Selector (`p`, `h2`, `button`)**: It Selects all HTML elements matching a specific tag name anywhere on the page. It has the lowest specificity (`0,0,1`).

- **Class Selector (`.featured`, `.price`)**: Selects all elements that include a given `class` attribute. Classes are reusable across multiple elements and have higher specificity (`0,1,0`) than element selectors. it starts with a dot (`.`).

- **ID Selector (`#products`)**: Selects one unique element with a matching `id` attribute. It carries high specificity (`1,0,0`), overriding both class and element rules. it starts with a (`#`) instead of a dot. it can be used once per page and elements can only have a single id value.

- **Descendant Selector (`#products button`)**: Uses a space combinator to select any matching element (`button`) nested anywhere inside an ancestor (`#products`), regardless of nesting depth.

- **Child Selector (`#products article > h3`)**: Uses the `>` combinator to select only direct children (`h3`) immediately inside a parent (`article`), ignoring deeper nested descendants.

- **Pseudo-Class Selector (`:hover`, `:disabled`, `:first-of-type`)**: Selects elements based on a dynamic user interaction state (`:hover`), form state (`:disabled`), or structural DOM position (`:first-of-type`, `:last-of-type`) without adding extra classes to the HTML. Pseudo-classes are selectors that start with a colon.
