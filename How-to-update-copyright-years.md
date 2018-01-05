In order to automatically update copyright years in all source file headers, run the following command on a Unix machine (macOS, Linux). Make sure to replace the old year and the new year with current values.

```
LC_CTYPE=C && LANG=C && find . -not \( -path ./.git -prune \) -type f -exec sed -i '' s/Copyright\ IBM\ Corp.\ 2014,2016./Copyright\ IBM\ Corp.\ 2014,2018./ {} +
```