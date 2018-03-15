## 1.執行指令的結果存入變數

## 2.印出變數
```
test=$(df -h)
echo $test
```

## 3.印顏色
```
RED='\033[0;31m'
END='\033[0m'
echo -e "安裝將會在${RED}5秒${EBD}後開始"
```

## 4.檢查資料夾是否存在，不存在就建立
```
if [ ! -d '/var/www/html' ]
then
  mkdir -p '/var/www/html'
fi
```

## 5. 檢查某隻檔案或Process 是否有在運行
```
if ps -ef | grep -v grep | grep main.php
then
  (有執行)
  exit 0
else
  (沒執行)
  exit 0
fi
```