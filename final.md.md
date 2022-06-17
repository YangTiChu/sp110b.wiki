# 筆記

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

---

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

---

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

[來源](https://www.slideshare.net/ccckmit/7-73472909)

[來源](https://www.slideshare.net/ccckmit/8-73472916)

---

## x86

[wiki](https://zh.m.wikipedia.org/zh-tw/X86)

[課堂記錄檔](https://www.facebook.com/814251892/videos/633620877726555/)

---

## 作業系統

### 五大功能模組

* 行程管理

* 記憶體管理

* 輸出入系統

* 檔案系統

* 使用者介面

### 程式、執行檔、行程

* 程式

&emsp;撰寫者用編輯器所寫的文字型檔案

* 執行檔

&emsp;用組譯器或編譯器將程式轉換成可執行檔

* 行程

&emsp;作業系統可將執行檔載入到記憶體後開始執行，這個「執行中的程式」就稱為行程

### 多工

具備多工能力的作業系統

例:MS.Windows、UNIX/Linux、Mac OSX

不具備多工能力的作業系統

例:MS.DOS

![單工多工比較](https://github.com/YangTiChu/sp110b/blob/master/%E5%96%AE%E5%B7%A5%E5%A4%9A%E5%B7%A5.png)

### 排程

* 基本排程方法

&emsp;先做排程 FCFS

&emsp;最短工作優先排程 SJF

&emsp;最短剩餘優先排程 SRF

&emsp;優先權排程 PS

&emsp;循環分時排程 RR

* 綜合性的排程

&emsp;多層佇列排程

&emsp;多層反饋佇列排程

### 執行緒

![行程VS執行緒](https://github.com/YangTiChu/sp110b/blob/master/%E8%A1%8C%E7%A8%8B%E5%9F%B7%E8%A1%8C%E7%B7%92.png)

[來源](https://speakerdeck.com/ccckmit/xi-tong-cheng-shi-di-10-zhang-zuo-ye-xi-tong?slide=2)







