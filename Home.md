**Design Philosophy**
- Explicit is better than implicit.
- Simple is better than complex.
- Flat is better than nested.
- Sparse is better than dense.
- Readability counts.

---

**Table of Contents**
- [Code Style](Code%20Style)
- [Scss](scss)

---

### Scss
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