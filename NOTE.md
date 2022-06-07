# 期末筆記

## 如何避免寫出悲劇的 C 語言
### 老師舉的例子

![image](https://user-images.githubusercontent.com/79679538/172467206-361c4165-4d70-41e3-a0fc-eb6f61b02a8b.png)
![image](https://user-images.githubusercontent.com/79679538/172467387-96669b8b-ca7a-46fc-8ca4-e6887469f4ed.png)

### 老師更改後的結果

![image](https://user-images.githubusercontent.com/79679538/172468285-8a76d8bd-da79-400b-927a-9c1a7cb3fb1e.png)

 還是不夠完美，因為這段程式用了malloc

![image](https://user-images.githubusercontent.com/79679538/172468704-f25388d5-bc76-4a73-afcf-cec9207ce6cd.png)

### malloc的優點
參考資料 http://squall.cs.ntou.edu.tw/cprog/old/Materials/DynamicMemoryAllocation.html
```
1.撰寫程式時程式設計者不需要限制程式所能處理的最多資料項目。
例如：

int iScore[50];
char *StudentName[50];
    .
    .
    .
如果在程式內限定這些陣列的大小是 50 的話， 這個程式就只能處理最多 50 個學生的資料， 如果學生人數多於 50 的話， 必須要更改程式重新編譯才可以正確工作， 如果是用動態配置的話就沒有這個問題︰
int numberOfStudents;
int *iScores;
char **studentName;
printf("請輸入學生人數︰");
scanf("%d",&numberOfStudents);
iScores = (int *) malloc(numberOfStudents*sizeof(int));
studentName = (char**) malloc(numberOfStudents*sizeof(char*));
    .
    .
    .
free(iScores);
free(studentName);
另外像文書編輯程式、 或是影像編輯應用程式通常不曉得要編輯的文件或是影像有多大， 因此通常以動態配置來取得存放這些資料的記憶體。

2.製作資料結構
例如︰串列 (List)，樹 (Tree)，不規則的多維陣列 (Triangular, Sparse...)...。

3.動態配置的記憶體其生命週期完全由程式設計者來控制：
其生成在 malloc() 函式， 終結在 free() 函式， 可以在任何看得到此記憶體位址的函式內存取此區域記憶體的變數內容， 不像區域性變數 (local variable) 只有在開始執行一函式時才生成， 函式一完畢立刻就終結， 不能再被使用。
```
### malloc的缺點

malloc分配過多，容易造成記憶體縫隙過多，會讓分配速度過慢。每次malloc都要檢查是否分配成功


### 觀察C語言標準函式庫設計
發現如:字串複製strcpy(a,b)，並沒有用到malloc。所以可以用無動態分配的淨式呼叫該函數。

### 淨式字串複製範例

![image](https://user-images.githubusercontent.com/79679538/172472072-ba658283-6bd3-44dc-87e9-dcbf88c163d8.png)

淨式程式速度可以很快，而且沒有分配失敗的問題。

###  修改後的結果
![image](https://user-images.githubusercontent.com/79679538/172472991-571e326d-65a7-4373-94cd-20ae9581ace1.png)


## 很多公司規定

malloc和free要成對出現，因為C語言的記憶體漏洞(Memory leak)非常可怕。

而且要避免程式出錯，每次分配後都要檢查是否非配成功。

老師的例子

![image](https://user-images.githubusercontent.com/79679538/172474783-7a078b1e-4806-46e0-b7f0-6b9e6bcd5b64.png)


## 學習C語言時要理解指標的意義
```
包含:元素指標 結構指標 函數指標
     
     字串 陣列與指標的關係

     如何用指標進行記憶體映射輸出入
```
函式指標

![image](https://user-images.githubusercontent.com/79679538/172475848-1954b7eb-14e2-48f6-89b4-7630dd0a80b2.png)

字串與陣列初始化

![image](https://user-images.githubusercontent.com/79679538/172475950-03cd68df-992a-4a58-9a46-5dd09e891d34.png)

結構陣列初始化

![image](https://user-images.githubusercontent.com/79679538/172476031-23c6fb57-fa43-4050-ad55-47cd6d578331.png)

整個結構的回傳

![image](https://user-images.githubusercontent.com/79679538/172476064-577b78cc-18bc-4c07-97e4-fbacd00f1dcc.png)





