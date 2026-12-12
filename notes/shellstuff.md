# Print All Files to Shell
Yeah yeah sometimes i use ai too -- sue me
```shell
find src -type f -name "*.py" -print0 | sort -z | while IFS= read -r -d '' file
do     echo
echo "=================================================="
echo "FILE: $file"
echo "=================================================="
cat "$file"
echo 
done
```
