옵스코드에서 처음 시작할 때 사용 할 수 있게 비어있는 쉐프 저장소 구성

* 다운로드 
<pre>
wget https://github.com/opscode/chef-repo/tarball/master
</pre>

* 압축해제
<pre>
tar xzvf master
</pre>

* 파일삭제 및 이동
<pre>
rm master
mv chef-chef-repo-605eeda/ chef-repo
</pre>

* 저장소 초기화 및 커밋
<pre>
git add .
git commit -m "initial commit"
git push -u origin master
</pre>