import pandas as pd
import tushare as ts
from datetime import datetime, date, timedelta
# 导入pymysql模块
import pymysql

def getNews():
    pro = ts.pro_api(token='da60a09732ba5c200a073513b6476f17a6e64aa16826e3610692e335')

    # 连接database
    conn = pymysql.connect(host="localhost", user="root",password="mysql",database="pydb",charset="utf8")
    # 得到一个可以执行SQL语句的光标对象
    cursor = conn.cursor()
    try:
        yesterday = (date.today() + timedelta(days = -1)).strftime("%Y%m%d")    # 昨天日期
        currentDate = yesterday
        print("当前日期：",currentDate)
    
        sql="select * from news where date=%s;"
        cursor.execute(sql,[currentDate])
        cursor.fetchall()
        rownumber = cursor.rownumber
        if rownumber>0:
            print("当日数据已经获得……")
            return
        df = pro.cctv_news(date=currentDate)
    
        sql="insert into news(date,title,content) values(%s,%s,%s);"
        # 执行sql语句
        # print(df.iterrows)
        for index,row in df.iterrows():
            cursor.execute(sql,(row['date'],row['title'],row['content']))
        conn.commit()   #把修改提交到数据库
        # 拿到我插入的这条数据的id
        last_id=cursor.lastrowid
        print('--->刚才插入的那条数据的id值是:',last_id)
    except Exception as e:
        print(e)
        conn.rollback()
    # 关闭光标对象
    cursor.close()
    # 关闭数据库连接
    conn.close()
