 curl -F "file=aaa.pdf" http://127.0.0.1:9002/api/upload?type=

注意，需要加@符号，表示是文件
 curl -F "file=@aaa.pdf" http://127.0.0.1:9002/api/upload?type=
