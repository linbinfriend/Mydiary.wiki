# 最新更新 2017.4.25

### how to install pip
`sudo easy_install pip `

### pip通过代理服务器在内网的安装方式：
sudo pip --proxy=http://username:password@proxyURL:portNumber install jieba


如何安装结巴（jieba）
> BindeiMac:~Rex $ sudo easy_install jieba
> Searching for jieba
> Reading https://pypi.python.org/simple/jieba/
> Best match: jieba 0.38
> Downloading https://pypi.python.org/packages/f6/86/9e721cc52075a07b7d07eb12bcb5dde771d35332a3dae1e14ae4290a197a/jieba-0.38.zip#md5=c4b5f25631218caec249837870ed067a
> Processing jieba-0.38.zip
> Writing /tmp/easy_install-iZPK05/jieba-0.38/setup.cfg
> Running jieba-0.38/setup.py -q bdist_egg --dist-dir /tmp/easy_install-iZPK05/jieba-0.38/egg-dist-tmp-ZWbOQ1
> zip_safe flag not set; analyzing archive contents...
> jieba._compat: module references __file__
> jieba.analyse.tfidf: module references __file__
> Adding jieba 0.38 to easy-install.pth file
> Installed /Library/Python/2.7/site-packages/jieba-0.38-py2.7.egg
> Processing dependencies for jieba
> Finished processing dependencies for jieba

结巴分词地址：https://github.com/fxsjy/jieba
> > sh-3.2# pip install matplotlib
> > Requirement already satisfied: matplotlib in /System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python
> > Requirement already satisfied: numpy>=1.5 in /System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python (from matplotlib)
> > Requirement already satisfied: python-dateutil in /System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python (from matplotlib)
> > Collecting tornado (from matplotlib)
> >   Downloading tornado-4.4.3.tar.gz (463kB)
> >     100% |████████████████████████████████| 471kB 1.5MB/s 
> > Requirement already satisfied: pyparsing>=1.5.6 in /System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python (from matplotlib)
> > Collecting nose (from matplotlib)
> >   Downloading nose-1.3.7-py2-none-any.whl (154kB)
> >     100% |████████████████████████████████| 163kB 2.5MB/s 
> > Collecting singledispatch (from tornado->matplotlib)
> >   Downloading singledispatch-3.4.0.3-py2.py3-none-any.whl
> > Collecting certifi (from tornado->matplotlib)
> >   Downloading certifi-2017.1.23-py2.py3-none-any.whl (382kB)
> >     100% |████████████████████████████████| 389kB 1.6MB/s 
> > Collecting backports_abc>=0.4 (from tornado->matplotlib)
> >   Downloading backports_abc-0.5-py2.py3-none-any.whl
> > Requirement already satisfied: six in /System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python (from singledispatch->tornado->matplotlib)
> > Installing collected packages: singledispatch, certifi, backports-abc, tornado, nose
> >   Running setup.py install for tornado ... done
> > Successfully installed backports-abc-0.5 certifi-2017.1.23 nose-1.3.7 singledispatch-3.4.0.3 tornado-4.4.3
sh-3.2# python2.7 -c 'import matplotlib; print matplotlib.__version__, matplotlib.__file__'
1.3.1 /System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/matplotlib/__init__.pyc
sh-3.2# 
sh-3.2# python
Python 2.7.10 (default, Jul 14 2015, 19:46:27) 
[GCC 4.2.1 Compatible Apple LLVM 6.0 (clang-600.0.39)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import numpy as np
>>> import pylab as pl
>>> x = [1,2,3,4,5]
>>> y = [1,4,9,16,25]
>>> pl.plot(x,y)
[<matplotlib.lines.Line2D object at 0x107602fd0>]
>>> pl.show
<function show at 0x102f7e8c0>
>>> pl.show()
>>> 


# sklearn

* http://www.cnblogs.com/ybjourney/p/4824903.html
* http://www.cnblogs.com/ybjourney/p/4793370.html

# theano