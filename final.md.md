# 第一週

## 執行
```
gcc 名稱.c -o 名稱
```

## 編譯連結
```
gcc main.c sum.c -o run 
./run 執行連結 (sum)
```

## 產生組合語言
```
gcc -S main.c -o main.s
gcc -S sum.c -o sum.s
```

## 組譯後連結
```
gcc main.s sum.s -o run
./run 執行連結(sum)
```

## 產生目的檔
```
gcc -c sum.c -o sum.o 
```

## g++的c++編譯器
```
g++ hello.cpp -o hello
g++ -S hello.cpp -o hello.s 組合語言
```

## 反組譯目的碼
```
objdump -d sum.o
```

## gdb除錯器
```
gcc fact.c -o fact

gcc -g fact.c -o fact 可被gdb除錯
->    gdb fact.exe
->    r 執行
->    break main 到main停下
->    r 執行(到main停下)
->    n 繼續
->    n 結束
->    n 完全結束
```

r:run

n:next

b:break

c:continue

p:print

s:step

# 第二週

![1](https://github.com/YangTiChu/sp110b/blob/master/1.png)

![指令格式](https://github.com/YangTiChu/sp110b/blob/master/%E6%8C%87%E4%BB%A4%E6%A0%BC%E5%BC%8F.png)

# 第三週

# 第四週

# 第五週

# 第六週

# 第七週

# 第八週(放假)

# 第九週

# 第十週

# 第十一週

# 第十二週

# 第十三週

# 第十四週

# 第十五週

# 第十六週

# 第十七週

# 第十八週



