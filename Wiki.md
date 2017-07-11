**Design Philosophy**
- Explicit is better than implicit.
- Simple is better than complex.
- Flat is better than nested.
- Sparse is better than dense.
- Readability counts.

---

## Scss
**Naming Structure**
<br>
Must use [BEM](http://getbem.com/introduction/) for Scss naming structure
<br>
<br>
**Changes to Vars**  
Vars should ONLY consist of global shared values. If a style attribute is component specific - it should be in the component's sass file and not in the global scope.  This will curtail future tech-debt and reinforce logical modularity.
<br>
<br>
**Avoid `@extend` at all costs**  
It makes the inspector extremely "noisy" when debugging and causes a substantial increase of CPU/RAM usage when compiling

---
## Code Style
Coding styles for both the JavaScript and Sass need to be agreed upon and strictly enforced for the sake of long-term maintainability
<br>
<br>
**Indentation**
<br>
Keep it indented by 4
<br>
<br>
### Linting Recommendations  
At the moment there will be no linting but in the future if there is some required look below
<br>
<br>
**Javascript**  
Implement a custom version of [StandardJS](https://standardjs.com), by extending it and adding the following rules instead:
```json
{
  "extends": "standard",
  "rules": {
    "brace-style": ["error", "stroustrup", { "allowSingleLine": false }],
    "curly": ["error", "multi"],
    "indent": ["error", 4],
    "one-var": ["error", { "const": "never" }],
    "operator-linebreak": ["error", "before"]
  }
}
```
**Sass**  
Leverage [Sass Lint](https://github.com/sasstools/sass-lint)