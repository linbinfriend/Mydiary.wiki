### test excel to mysql on mac,  navicat is only success in windows 
```
#coding=utf-8
'''
Created on Apr 24, 2017

@author: linbin
将excel中的数据导入mysql数据库中
'''

import mysql.connector
import xlrd
import os,sys


#数据库全局配置
config= {
    'user':'linbin',
    'password':'linbin',
    'host':'127.0.0.1',
    'database':'problem',
    'raise_on_warnings':True,
    }

def fromexceltomysql():
    book = xlrd.open_workbook("../../201605.xlsx")
    sheet = book.sheet_by_name("sheet1")
    
    cnx = mysql.connector.connect(**config)
    cursor=cnx.cursor()
    
    query="""INSERT INTO incident(`ID`,`STATUS`,`LOCATION`,`REGION`,`COUNTRY`,`SERVICE`,`CATEGORY`,`AREA`, \
    `SUBAREA`,`SOURCE`,`IMPACT`,`URGENCY`,`KNOWLEDGE`,`CLOSURECODE`,`FOLDER`,`OPENEDBY`,`ASSIGNMENT`,`CLOSEDBY`,\
    `CLOSEASSIGNMENT`,`TITLE`,`DESCRIPTION`,`SOLUTION`,`OPENDATE`,`OPENTIME`,`CLOSEDATE`,`CLOSETIME`,
    `INTERACIONSLA`,`INCIDENTSLA`,`CONTACT`,`NATIONALITY`,`COMPANY`,`FULLNAME`,`USERTYPE`, \
    `NOTIFYBY`,`ESSENTRY`,`RESOLVEDBY`,`RESOLVEBYASSIGN`,`ASSIGNMENTGROUP`,`ASSIGNEE`,`RESOLVEDATE`,`RESOLVETIME`,\
    `SLAASSIGNMENT`,`SLAASSIGNEE`) VALUES(%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,\
    %s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s)
    """
    querytest= " insert into incident(id,title) values(%s,%s)"
    
    for r in range(1,sheet.nrows):
        valuestest=[]
        for j in range(0,43):
            valuestest.append(sheet.cell(r,j).value) 
        #=======================================================================
        # sqlid=sheet.cell(r,0).value
        # sqlstatus=sheet.cell
        # sqltitle=sheet.cell(r,19).value
        # print sqlid
        # print sqltitle
        #=======================================================================
        #valuestest =[sqlid,sqltitle]
        try:
            cursor.execute(query,valuestest)
            cnx.commit()
        except Exception as e:
            print("=========execute sql is error %d,%d==============="%(r,j))
        percent=float(r)/float(sheet.nrows)
        print("%d is success insert,finished %.2f%%"%(r,percent*100))
    
    cursor.close()
    cnx.commit()
    cnx.close()

def testexcel():
    "测试读取excel表格中的数据"
    book = xlrd.open_workbook("../../test11.xlsx")
    sheet = book.sheet_by_name("sheet1")
    print(sheet.nrows)
    print(sheet.ncols)
    for r in range(1,sheet.nrows):
        print sheet.cell(r,0).value
        print sheet.cell(r,19).value
    
    


def testmysql():
    "测试连接数据库，并读取数据"
    cnx = mysql.connector.connect(**config)
    cursor=cnx.cursor()
    query=("select id, title from incident")
    cursor.execute(query)
    for id ,title in cursor:
        print(id)
        print(title)
    cnx.close()


if __name__ == '__main__':
    #pass
    #testexcel()
    #print(os.path.abspath(sys.argv[0]))
    fromexceltomysql()
    
```