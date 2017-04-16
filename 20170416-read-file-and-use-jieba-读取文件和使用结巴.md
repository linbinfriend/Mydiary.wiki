```
import sys  #引入系统模块，可以输入输出
import os 
import jieba  #引入结巴分词模块
#import __future__  import print_function, unicode_literals

#自定义常量                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
PRE_INPUT_FILE="preinputfile.txt"
PRE_OUTPUT_FILE="preoutputfile.txt"

#测试模块
def testopenfile():
    f = open(PRE_INPUT_FILE,'r')
    for eachLine in f:
        print eachLine
    f.close()
def testjieba():
    f = open(PRE_INPUT_FILE,'r')
    for eachLine in f:
        seg_list = jieba.cut(eachLine,cut_all=False)
        print ",".join(seg_list)  
    f.close()
def testoutputfile():
    fi = open(PRE_INPUT_FILE,'r')
    fo = open(PRE_OUTPUT_FILE,'w')
    for eachLine in fi:
        seg_list = jieba.lcut(eachLine.strip(),cut_all=False)
        #fo.writelines(str(seg_list))
        for w in seg_list:
            s = w.encode("utf-8").strip()
            if s is not None:
                print s, type(s)
                fo.write(s+",")
        fo.write("\n")
        #print ",".join(seg_list)
        #=======================================================================
        # s = ""
        # s = [s+ words.word for words in seg_list]
        # fo.write(s)
        #=======================================================================
    # fo.write("just for test")
    #print os.getcwd()
    fi.close()
    fo.close()
    
if __name__ == '__main__':
    #pass
    testoutputfile()
```
http://blog.csdn.net/huludan/article/details/51674416