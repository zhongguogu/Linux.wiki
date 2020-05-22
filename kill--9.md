#! /bin/bash
cd "$(dirname "$0")"
#! /bin/bash
pid=`lsof -i:9100 | awk '{print $2}' | grep -v 'PID'`
cd "$(dirname "$0")"

if [ "${pid}X" != "X" ]; 
 then
    echo "$(date "+%Y-%m-%d %H:%M:%S") stop service, port 9100  pid ${pid} is exist. will  kill it." >> monitor.log
    kill -9 ${pid}
   else
    echo "$(date "+%Y-%m-%d %H:%M:%S") stop service port 9100  pid ${pid} is not exist. no need stop." >> monitor.log
 fi