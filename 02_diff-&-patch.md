### get the difference between 2 files/folders
```
diff -ruN initialFolder/ UpdatedFolder > file.patch

```
### update the initial folder/file using patch file to the updated folder
```
patch.exe -p1 -s < file.patch
```