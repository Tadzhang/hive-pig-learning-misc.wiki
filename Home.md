Welcome to the hive-pig-learning-misc wiki!

hive max using struct    
http://stackoverflow.com/questions/13523049/hive-sql-find-the-latest-record

pig foreach nested    
http://stackoverflow.com/questions/22196120/filtering-inside-a-foreach-block-by-a-condition-value-calculated-inside-the-same

pig merge parts    
grunt> fs -getmerge  <Pig output file> <local file>
grunt> fs -getmerge test/part-* ./output.csv

pig cheatsheet    
http://www.cnblogs.com/siwei1988/archive/2012/08/06/2624912.html

pig parameters substitution    
http://stackoverflow.com/questions/28657593/parameter-substitution-in-pig    
http://blogs.msdn.com/b/bigdatasupport/archive/2014/08/12/passing-parameters-to-pig-latin-scripts.aspx    

command substitution    
e.g. pig -p input="$(echo {20160218..20160224} | tr ' ' ,)" -f cart_abandonment.pig    
http://mywiki.wooledge.org/CommandSubstitution

Pig bag to map, kay value pair operation tips    
Transform bag of key-value tuples to map in Apache Pig!!!    
http://stackoverflow.com/questions/17847970/transform-bag-of-key-value-tuples-to-map-in-apache-pig
