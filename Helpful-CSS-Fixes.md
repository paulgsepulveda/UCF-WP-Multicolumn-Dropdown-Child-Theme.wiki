In case a dropdown menu is required where the sub-headings are not active links and should not have misleading cursor behavior, the CSS below can be added to disable it for a specific menu X (where X is the menu slow number):

```
#header-menu-2 .com-dropdown .com-submenu-header > a:first-child {
	pointer-events: none; 
	cursor: default;
}
```