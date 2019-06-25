```javascript
var doc = new DOMParser().parseFromString(document.body.firstElementChild.innerText, 'text/html');
[...dom.head.children].forEach(el => document.head.appendChild(el));
document.body.innerHTML = dom.body.innerHTML;
```
With entry point at
```https://raw.githubusercontent.com/askirmas/json2react-project/{branch or commit}/index.html```:
- [https://raw.githubusercontent.com/askirmas/json2react-project/**gh-pages**/index.html](https://raw.githubusercontent.com/askirmas/json2react-project/gh-pages/index.html)
- [https://raw.githubusercontent.com/askirmas/json2react-project/**0de50792a16b93441ad79af58dd9e8a91e8d849a**/index.html](https://raw.githubusercontent.com/askirmas/json2react-project/0de50792a16b93441ad79af58dd9e8a91e8d849a/index.html)