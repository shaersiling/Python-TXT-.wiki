f = open("D:\pycharm2017pjb\hw.txt")             # 返回一个文件对象
line = f.readline()             # 调用文件的 readline()方法
while line:
    #print(line)              # 后面跟 ',' 将忽略换行符
    print(line)# 在 Python 3中使用
    line = f.readline()

f.close()