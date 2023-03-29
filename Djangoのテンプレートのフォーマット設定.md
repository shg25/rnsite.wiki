[ここ](https://stackoverflow.com/questions/42170561/vscode-html-autoformat-on-django-template#answer-63767993)のコメント通りでいけた


以下、引用

`settings.json`に以下を　追記
```
"files.associations": {
   "**/*.html": "html",
   "**/templates/*/*.html": "django-html",
   "**/templates/*": "django-txt",
   "**/requirements{/**,*}.{txt,in}": "pip-requirements"
},

"emmet.includeLanguages": {
   "django-html": "html"
},
```

`Beautify`をインストールして`settings.json`に以下を追加
```
"beautify.language": {
   "html": [
       "htm",
       "html",
       "django-html"
   ]
},
```

VSCodeを再起動する