# MISC

## Maven

maven在pom文件里引用本地jar

    <dependency> 
        <groupId>org.apache</groupId> 
        <artifactId>common</artifactId> 
        <version>3.1</version> 
        <scope>system</scope> 
        <systemPath>d:/apacheXXX-common.jar</systemPath> 
    </dependency>

mvn archetype:generate -DarchetypeCatalog=internal

<pre>
mvn deploy:deploy-file \
    -DgroupId=com.yourname.jgoodies \
    -DartifactId=jgoodies-forms \
    -Dversion=1.50 \
    -Dfile=/path/to/jgoodies-1.50.jar \
    -Dpackaging=jar \
    -Durl=file://path/to/your/local/repository 
	
mvn install:install-file \
    -DgroupId=org.python \
    -DartifactId=jython-standalone \
    -Dversion=2.7.1 \
    -Dfile=/home/ubuntu/Downloads/jython-standalone-2.7.1.jar \
    -Dpackaging=jar \
#    -Durl=/home/ubuntu/.m2/repository/ 

For the sources:

mvn deploy:deploy-file \
    -DgroupId=com.yourname.jgoodies \
    -DartifactId=jgoodies-forms \
    -Dversion=1.50 \
    -Dfile=/path/to/jgoodies-sources.jar \
    -Dpackaging=jar \
    -Durl=file://path/to/your/local/repository \
    -Dclassifier=sources

For the javadoc:

mvn deploy:deploy-file \
    -DgroupId=com.yourname.jgoodies \
    -DartifactId=jgoodies-forms \
    -Dversion=1.50 \
    -Dfile=/path/to/jgoodies-javadoc.jar \
    -Dpackaging=jar \
    -Durl=file://path/to/your/local/repository \
    -Dclassifier=javadoc

Note that this will generate a standard POM, so you won't have the dependencies of 

JGoodies (if any) pulled automatically but have to specify them manually in your project.

</pre>

修改tomcat下conf目录下tomcat-users.xml

添加一行

<user username="tomcat" password="tomcat" roles="manager-gui,manager-script"/>

然后在创建的pom文件中引入tomcat插件
    <pluginRepositories>
    
    <pluginRepository>
    
    <id>tomcat8-plugin</id>
    
    <url>https://artifacts.alfresco.com/nexus/content/repositories/public/</url>
    
    </pluginRepository>
    
    </pluginRepositories>
    
    <build>
    
    <plugins>
    
    <!-- 配置Tomcat插件 -->
    
    <plugin>
    
    <groupId>org.apache.tomcat.maven</groupId>
    
    <artifactId>tomcat8-maven-plugin</artifactId>
    
    <version>3.0-r1756463</version>
    
    <configuration>
    
    <!-- 这里配置端口号和访问路径 -->
    
    <path>/zxl</path>
    
    <url>http://localhost:8080/manager/text</url>
    
    <username>tomcat</username>
    
    <password>tomcat</password>
    
    </configuration>
    
    </plugin>
    
    </plugins>
    
    </build>

## Some tips

<pre>
[root@centos-01 yum.repos.d]# cat init/local.repo
[InstallationMedia]
name=CentosLocalInstallation
#baseurl=file:///media/cdr
baseurl=file:///media/CentOS_6.6_Final
enabled=1
gpgcheck=0
#CentOS_6.6_Final
</pre>


<table style="margin:1em 2em; padding:0px; word-break:break-all; word-wrap:break-word; border-collapse:collapse; border:none; width:auto; font-size:14px; font-family:Helvetica,Arial,sans-serif; background:transparent">
<tbody style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
说明</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/Redhat" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">Redhat</a></td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/Debian" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">Debian</a></td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
更新缓存</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<span style="color:rgb(54,46,43); line-height:20px">yum makecache</span></td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/apt" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">apt</a>-get
 update</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
更新包</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>&nbsp;update</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/apt" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">apt</a>-get
 upgrade</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
检索包</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>&nbsp;search</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/apt" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">apt</a>-<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/cache" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">cache</a>&nbsp;search</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
检索包内文件</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>&nbsp;provides</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/apt" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">apt</a>-file
 search</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
安装指定的包</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>&nbsp;install</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/apt" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">apt</a>-get
 install</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
删除指定的包</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>&nbsp;remove</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/apt" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">apt</a>-get
 remove</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
显示指定包的信息</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>&nbsp;info</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/apt" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">apt</a>-<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/cache" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">cache</a>&nbsp;show</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
显示包所在组的一览</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>&nbsp;grouplist</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
-</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
显示指定包所在组的信息</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>&nbsp;groupinfo</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
-</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
安装指定的包组</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>&nbsp;groupinstall</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
-</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
删除指定的包组</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>&nbsp;groupremove</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
-</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
参考库的设定文件</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
/etc/<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/yum" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">yum</a>.repos.d/*</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
/etc/<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/apt" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">apt</a>/sources.list</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
安装完的包的列表</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/rpm" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">rpm</a>&nbsp;-qa</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
dpkg-query -l</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
显示安装完的指定包的信息</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/rpm" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">rpm</a>&nbsp;-qi</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/apt" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">apt</a>-<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/cache" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">cache</a>&nbsp;show</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
安装完的指定包内的文件列表</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/rpm" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">rpm</a>&nbsp;-ql</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
dpkg-query -L</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
安装完的包的信赖包的列表</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/rpm" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">rpm</a>&nbsp;-<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/qR" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">qR</a></td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/apt" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">apt</a>-<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/cache" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">cache</a>&nbsp;depends</td>
</tr>
<tr style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word">
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
安装完的文件信赖的包</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/rpm" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">rpm</a>&nbsp;-<a target="_blank" class="keyword" href="http://d.hatena.ne.jp/keyword/qR" style="margin:0px; padding:0px; word-break:break-all; word-wrap:break-word; color:rgb(51,51,51); text-decoration:none; border-bottom-style:dashed; border-bottom-width:1px; border-bottom-color:rgb(221,221,221)">q</a>f</td>
<td style="margin:0px; padding:0.4em; word-break:break-all; word-wrap:break-word; color:rgb(34,34,34); border:1px solid rgb(170,170,170); line-height:1.4; font-size:13px; background:rgb(252,252,252)">
dpkg -S</td>
</tr>
</tbody>
</table>


# sed
## 匹配换行符

`
sed -i -e ':a' -e 'N' -e '$!ba' -e 's#trans-log-table>\n\s\+<connection />\n\s\+<schema />\n\s\+<table />\n#trans-log-table> <connection>payment_dwh</connection> <schema>public</schema> <table>audit_trans_log</table>#g' 
 -e s'#channel-log-table>\n\s\+<connection />\n\s\+<schema />\n\s\+<table />\n#channel-log-table> <connection>payment_dwh</connection> <schema>public</schema> <table>audit_channel_log</table>#g'
 -e s'#job-log-table>\n\s\+<connection />\n\s\+<schema />\n\s\+<table />\n#job-log-table> <connection>payment_dwh</connection> <schema>public</schema> <table>audit_job_log</table> #g' 
 -e s'#jobentry-log-table>\n\s\+<connection />\n\s\+<schema />\n\s\+<table />\n#jobentry-log-table> <connection>payment_dwh</connection> <schema>public</schema> <table>audit_job_entry_log</table>#g' 
  load_dim_payer\ -\ 副本.ktr  | grep xxx
`


sed -i -e ':a' -e 'N' -e '$!ba' -e 's#trans-log-table>\n\s\+<connection />\n\s\+<schema />\n\s\+<table />\n#trans-log-table> <connection>payment_dwh</connection> <schema>public</schema> <table>audit_trans_log</table>#g' \
 -e s'#channel-log-table>\n\s\+<connection />\n\s\+<schema />\n\s\+<table />\n#channel-log-table> <connection>payment_dwh</connection> <schema>public</schema> <table>audit_channel_log</table>#g' \
 -e s'#job-log-table>\n\s\+<connection />\n\s\+<schema />\n\s\+<table />\n#job-log-table> <connection>payment_dwh</connection> <schema>public</schema> <table>audit_job_log</table> #g' \
 -e s'#jobentry-log-table>\n\s\+<connection />\n\s\+<schema />\n\s\+<table />\n#jobentry-log-table> <connection>payment_dwh</connection> <schema>public</schema> <table>audit_job_entry_log</table>#g' \
  load_dim_payer\ -\ 副本.ktr  | grep xxx

