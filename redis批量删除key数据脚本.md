<pre>
redis-cli -h {host} -a {password} keys {*keys*} | xargs redis-cli -h {host} -a {password} del
</pre>
保存成文件