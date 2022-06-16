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

[來源](https://youtu.be/uscqVUP-9uM)

# 第二週

## CPE0

CPU0 一個簡易的32為原處理器

CPU0 = ALU + 暫存器 + 控制單元

暫存器

 R0

 R1~R15 共15個可存取暫存器

 R12 狀態暫存器

 R13 堆疊暫存器

 R14 連結暫存器

 R15 程式計數器

### 架構圖

![1](https://github.com/YangTiChu/sp110b/blob/master/1.png)

### 指令格式

![指令格式](https://github.com/YangTiChu/sp110b/blob/master/%E6%8C%87%E4%BB%A4%E6%A0%BC%E5%BC%8F.png)

### 指令集

![載入](https://github.com/YangTiChu/sp110b/blob/master/%E8%BC%89%E5%85%A5%E5%84%B2%E5%AD%98.png)

![運算](https://github.com/YangTiChu/sp110b/blob/master/%E9%81%8B%E7%AE%97%E6%8C%87%E4%BB%A4.png)

![跳躍](https://github.com/YangTiChu/sp110b/blob/master/%E8%B7%B3%E8%BA%8D%E6%8C%87%E4%BB%A4.png)

![堆疊](https://github.com/YangTiChu/sp110b/blob/master/%E5%A0%86%E7%96%8A%E6%8C%87%E4%BB%A4.png)

[來源](https://www.slideshare.net/ccckmit/2-73472886)

# 第三、四週

## 高階語言

高階語言的核心是「語法理論」

* 利用生成規則描述程式的語法。

* 根據生成規則撰寫剖析程式，轉換成語法樹。

* 對語法樹進行「解釋」或「編譯」的動作。

![編譯器VS直譯器](https://github.com/YangTiChu/sp110b/blob/master/%E7%B7%A8%E8%AD%AF%E5%99%A8%E7%9B%B4%E8%AD%AF%E5%99%A8.png)

## 語法理論

* 詞彙層次 -- 使用Regular Expression

* 語句層次 -- 使用Context-Free Grammar

&emsp;兩者皆可用 生成規則 描述。

## 生成規則

### BNF規則

* BNF (Backus-Naur Form)

&emsp;為了描述程式語言而發展出來的。

&emsp;生成語法是為了描述自然語言所發展出來的。

&emsp;因兩者幾乎相同，而後多不進行區分。

* EBNF (Extended Backus-Naur Form)

&emsp;BNF的延伸

## 編譯器

### 編譯器六大階段

![文](https://github.com/YangTiChu/sp110b/blob/master/%E5%85%AD%E5%A4%A7%E9%9A%8E%E6%AE%B5.png)

![圖](https://github.com/YangTiChu/sp110b/blob/master/6%E5%A4%A7%E6%AE%B5%E5%9C%96.png)

---

[來源](https://www.slideshare.net/ccckmit/7-73472909)

[來源](https://www.slideshare.net/ccckmit/8-73472916)

# 第五週

## C6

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



