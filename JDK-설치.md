## JDK를 설치하는 recipe를 작성한다.

## logstash 를 설치하려고 하니 JDK 가 필요하다.. 그래서 찾아봤다.

https://supermarket.chef.io/cookbooks/java

### 사용법이 어렵다정리 필요.

#### cookbook 을 생성한다.

<pre>

chef generate cookbook [cookbook name] [path]
</pre>
내가하고자 하는것이 logstash 이므로(/cookbooks 폴더에서실행)
<pre>
chef generate cookbook logstash
</pre>
### metadata.rb에 java depends 를 추가해준다.

- metadata.rb
<pre>
#depends
depends 'apt', '~> 2.9.2'
depends 'java', '~> 1.42.0'
</pre>