#### 1. mac下如何将java文件由GBK转换为UTF 8
```sh
find *.java -exec sh -c "iconv -f GBK -t UTF8 {} > {}.java" \;
```
#### 2. 查找关键字符,并安装竖线风格分割
```sh
grep "SHOW-LOG" common-default.log|awk -F '|' '{if($5>300)print $0}'
pgm recseserver 'grep hot_comment_recommend_time_used_long logs/recse/solutions-error.log'|awk '{if($2>20)print $0}'
```
#### 3. 在日志文件solutions-error.log查询一小时以前,包含字符930
```sh
grep "^$(date -d -18hour +'%Y-%m-%d %H')" solutions-error.log|grep 930
```
#### 4. 统计 TR 耗时
```sh
pgm -b recproxyserver 'grep  getRecommend logs/tracelog/rpc-server-digest.log.2016-03-19'|awk -F ',' '{print $13}'|awk -F 'm' '{if($1>3000)print $1}'|grep -c "^[1-9]"
```