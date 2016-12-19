Welcome to the 2016fallcp_hw wiki!
sheep


W1、W2：

機械設計工程課程倉儲 https://github.com/mdecourse

創造力=自學能力(英文+知識)+程式能力(邏輯+數學)+想像力(勇於挑戰)

來學校原因：1.學習團隊 2.網路上資料太多

Fork 到機械設計課程倉儲

Fork定義：為一種特殊連結，下層可提交改版內容，由上層同意才可正式改版，達到共同維護倉儲的效果

建立自己的倉儲，以"s"加學號建立=s40523241========個人倉儲：https://github.com/s40523241

建立個人網頁，以"s"+學號.github.io：https://s40523241.github.io/

W3：

課程導引網誌: http://chiamingyen.github.io/kmolab/blog/tag/2016fallcp.html

程式能力：工具、特定格式 口語、文字、2D、3D、理論分析、實作=>表達程式能力 程式學習順序：Python3==>javascript==>C==>C++==>java

w4
1.學校網路 至GOOGLE網際網路的區域網路LAN設定 位置:proxy.mde.tw 連接阜:3128

2.確認自己為2016fallcp的協同者.將組員學號輸入.

3.建立vimeo帳戶 觀看影片操作 https://vimeo.com/user24079973

註解:在github中執行的為遠端(線上),使git clone將github中的倉儲下載到近端(自己的電腦).

至 http://140.130.17.17/public/2016fall 下載隨身程式系統mini2016fall.

課程導引網誌: http://chiamingyen.github.io/kmolab/blog/tag/2016fallcp.html

@不懂如何用筆電開啟cmd無法git clone自己的倉儲及 建立gh-pages分支的清楚步驟.

w5

國慶日放假

w6
下載shareX : https://getsharex.com/

上傳影片到vimeo : https://vimeo.com/

LEO:

ctrl+u 向上移動

ctrl+d 向下移動

ctrl+r 向右移動

ctrl+l 向左移動

ctrl+i 新增內容

w7
學習SciTE和leo的使用方法

SciTE:

'''

data3 = open("w6_group.txt").read()

'''

data3 = open("w6_list.txt").read()

print(data3)

'''

group = data3.splitlines()

1#print(len(group))

result_g = []

registered = []

for line in group:

(去除每一行最後的空白成員)

sline = line.split(",")

#print(sline )

(再將各組切成個別成員)

for m in sline:

result_g.append(m)
print(result_g)

'''

registered = data.splitlines()[:-1]

w8
迴圈: data2 = open("w6_group.txt").read()

print(data2)

group = data2.splitlines()

print(group)

print(group[0])

result_g = [] for i in group: #print(i) #print(i.split(",")[:-1]) for j in i.split(",")[:-1]: result_g .append(j)

print(result_g)

data3 = open("w6_list.txt").read() registered = data3.splitlines()

print(registered )

for m in registered: if m not in result_g: print(m)