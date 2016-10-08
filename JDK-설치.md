
## JDK를 설치하는 recipe를 작성한다.

## logstash 를 설치하려고 하니 JDK 가 필요하다.. 그래서 찾아봤다.

https://supermarket.chef.io/cookbooks/java

### 사용법이 어렵다정리 필요.

### cookbook 을 생성한다.

<pre>

chef generate cookbook [cookbook name] [path]
</pre>
내가하고자 하는것이 logstash 이므로(/cookbooks 폴더에서실행)
<pre>
chef generate cookbook logstash
</pre>
### metadata.rb 작성

#### metadata.rb에 java depends 를 추가해준다.
- metadata.rb
<pre>
#depends
depends 'apt', '~> 2.9.2'
depends 'java', '~> 1.42.0'
</pre>

###사용법을 살펴보다
> This cookbook installs a Java JDK/JRE. It defaults to installing OpenJDK, but it can also install Oracle and IBM JDKs.

> Usage

>Simply include the java recipe wherever you would like Java installed, such as a run list (recipe[java]) or a cookbook (include_recipe 'java'). By default, OpenJDK 6 is installed. The install_flavor attribute is used to determine which JDK to install (OpenJDK, Oracle, IBM, or Windows), and jdk_version specifies which version to install (currently 6 and 7 are supported for all JDK types, 8 for Oracle only).

oracl,ibm, openjdk 를 이용가능하고 기본값으로는 OpenJDK 6 가 설치된다고 한다.

내가 하고자 하는 것은 oracle jdk 이므로 

속성을 살펴봤다.
> Attributes

>See attributes/default.rb for default values.

oracle jdk 8을 하려면 아래와 같이 하면될듯..
<pre>
node['java']['install_flavor'] = 'oracle'
node['java']['jdk_version'] = '8'
</pre>

### recipes 작성
- recipes/default.rb

<pre>
include_recipe 'java'
</pre>

### kitchen 에서 실행해봤다.
<pre>
kitchen create
</pre>

### default 로 설치가되다..
<pre>
vagrant@default-opscode-ubuntu-1404:~$ java -version
java version "1.6.0_40"
OpenJDK Runtime Environment (IcedTea6 1.13.12) (6b40-1.13.12-0ubuntu0.14.04.2)
OpenJDK 64-Bit Server VM (build 23.40-b40, mixed mode)
vagrant@default-opscode-ubuntu-1404:~$ echo $JAVA_HOME
/usr/lib/jvm/java-6-openjdk-amd64
</pre>

### attribute 작성
이제 oracle jdk 설정을 추가해준다.
<pre>
chef generate attribute .
</pre>

- attributes/default.rb
<pre>
default['java']['install_flavor'] = 'oracle'
default['java']['jdk_version'] = '8'
</pre>

<pre>
kitchen converge
</pre>

에러를 볼수있다.
<pre>
Recipe: java::oracle
         * apt_package[tar] action install (up to date)
         * java_ark[jdk] action install[2016-10-08T00:33:27+00:00] FATAL: You must set the attribute node['java']['oracle']['accept_oracle_download_terms'] to true if you want to download directly from the oracle site!
</pre>

node['java']['oracle']['accept_oracle_download_terms'] 를 true로 해주란다. 

<pre>
default['java']['install_flavor'] = 'oracle'
default['java']['jdk_version'] = '8'
default['java']['oracle']['accept_oracle_download_terms'] = true
</pre>
<pre>
kitchen login
</pre>
Java 버전을 보면 워하는 버전으로 나와있다.
<pre>
vagrant@default-opscode-ubuntu-1404:~$ java -version
java version "1.8.0_101"
Java(TM) SE Runtime Environment (build 1.8.0_101-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.101-b13, mixed mode)
vagrant@default-opscode-ubuntu-1404:~$ echo $JAVA_HOME
/usr/lib/jvm/java-8-oracle-amd64
<pre>

JAVA HOME 을 변경해보자.
