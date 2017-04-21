### mysql 
mysql -u root -p 
### 如何导入数据
可以通过mysql workbench导入，可识别excel中的标题栏，自动生成字段。
注意：先保存为csv文件，然后保留非常小的数据集，在选择行分割的时候，一定要定制下，否则总是提示too long,估计是将所有行标题看成是一行了。
