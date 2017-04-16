```#!--encoding=utf-8
'''
Created on Apr 17, 2017

@author: binlin
'''
from __future__ import print_function
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.feature_extraction.text import HashingVectorizer
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans,MiniBatchKMeans
from prohandle import *
from cPickle import load
from mailcap import show
import codecs


def loadDataset(srcfile=PRE_OUTPUT_FILE):
    "导入文本数据集,此处把每一行当成数据集中的一个条目，可以根据需要来设定条目"
    f = codecs.open(srcfile,'r','utf-8')
    dataset = []
    for line in f.readlines():
        dataset.append(line)
    f.close()
    return dataset

def transform(dataset,n_features=10):
    "将数据集中的每个条目转换成向量，向量的维度数量由特征点数量决定，即向量维度＝特征点数量"
    #===========================================================================
    # for item in vectorizer.vocabulary_:
    #     print(item)
    # print(X.todense())
    # vectorizer指的是特征点数（此处缺省为10维向量）的词向量，这些词汇是10个高频词汇“有人，指示，网络，中国，系统，无法，打不开，央视，重要，习近平”
    # X 为数据集中每个数据条目的向量（已归一化为1)
    #===========================================================================
    vectorizer = TfidfVectorizer(max_df=0.5,max_features=n_features,min_df=1,use_idf=True)
    X = vectorizer.fit_transform(dataset)
    return X,vectorizer

def train(X,vectorizer, true_k=10,minibatch=False,showLable =False):
    "输入：数据集的向量，多少簇，输出：Ｋ族分类"
    if minibatch:
        km = MiniBatchKMeans(n_clusters=true_k,init='k-means++',n_init=1,
                             init_size=1000,batch_size=1000,verbose=False)
    else:
        km = KMeans(n_clusters=true_k,init='k-means++',max_iter=300,n_init=1,verbose=False)
    km.fit(X)
    
    if showLable:
        print("Top terms per cluster:")
        order_centroids= km.cluster_centers_.argsort()[:,::-1]
        terms =vectorizer.get_feature_names()
        print(vectorizer.get_stop_words())
        for i in range(true_k):
            print("Cluster %d:" % i ,end='')
            for ind in order_centroids[i,:10]:
                print(' %s' % terms[ind],end='')
            print()
    result = list(km.predict(X))
    print('Cluster distribution:')
    print(dict([(i,result.count(i)) for i in result]))
    return -km.score(X)


def test():
    dataset = loadDataset()
    print("%d documents" % len(dataset))
    X, vectorizer = transform(dataset, n_features=100)
    true_ks =[]
    scores =[]
    for i in xrange(3,28,1):
        score = train(X,vectorizer,true_k=i)/len(dataset)
        print(i,score)
        true_ks.append(i)
        scores.append(score)
    plt.figure(figsize=(8,4))
    plt.plot(true_ks, scores, label="error",color="red",linewidth=1)
    plt.xlabel("n_features")
    plt.ylabel("error")
    plt.legend()
    plt.show()
    
def out():
    dataset = loadDataset()
    X, vectorizer = transform(dataset, n_features=50)
    for item in vectorizer.vocabulary_:
        print(item)
    print(X.todense())
    score = train(X,vectorizer,minibatch=False, true_k=4,showLable=True)/len(dataset)
    print(score)


if __name__ == '__main__':
    #pass
    #print(line.encode("utf-8") for line in loadDataset())
    #===========================================================================
    # d = loadDataset()
    # print(type(d))
    # print(len(d))
    # for item in d: 
    #     print(item)
    #===========================================================================
    out()
    test()
    
```