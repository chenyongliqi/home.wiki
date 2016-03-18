#### 1. mac下如何将java文件由GBK转换为UTF 8
```sh
find *.java -exec sh -c "iconv -f GBK -t UTF8 {} > {}.java" \;
```
#### 2. 查找关键字符,并安装竖线风格分割
```sh
grep "SHOW-LOG" common-default.log|awk -F '|' '{if($5>300)print $0}'
pgm recseserver 'grep hot_comment_recommend_time_used_long logs/recse/solutions-error.log'|awk '{if($2>20)print $0}'
```