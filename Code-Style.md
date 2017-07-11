#### Code Style
Coding styles for both the JavaScript and Sass need to be agreed upon and strictly enforced for the sake of long-term maintainability
<br>
<br>
**Indentation**
<br>
Keep it indented by 4
<br>
<br>
## Linting Recommendations**  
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