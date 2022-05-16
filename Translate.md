## Fork

Go to <https://github.com/fuckur-mom/home/fork> and fork this repository to your own account.

> If you have forked, make sure your repository is in the same git version as the main repository main branch.

## Edit

You can open the web editor provided by GitHub by pressing the `.` key. Of course, we prefer to use a local editor such as WebStorm.

You need to make the following changes:

1. Create a ts file with the country code as the file name in the `src/lang/translation` directory, such as `zh-CN.ts`.
2. Copy the content of the original file `en-US.ts` into your own file and translate it.
3. Edit the `src/lang/translation/index.ts` file and add the corresponding language declaration according to the existing example. Mainly `import zhCN from "./zh-CN";` in the header and `"zh-CN": zhCN,` inside the object
4. Edit the `src/lang/index.ts` file and add the name of the corresponding language in the `languages` object, for example `"zh-CN": "简体中文（中国大陆）",`

## Commit

The submission of translation content needs to strictly follow our Commit Log specification.

We have stricter regulations on Commit Log. The format is as follows:

```
[type]: [major changes description]

* [Detail]
* [Detail]
...
```

For example：

```
Translate: zh-TW translation by bruce081
```

Type can choose from the following:

* Translate (For translation creating and updating)
* Fix (For fixing translations which did not commit by yourself)

