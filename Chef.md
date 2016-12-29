#  Create the cookbook
```shell
$ cd chef-repo
$ mkdir cookbooks 
$ chef generate cookbook cookbooks/cookbookname
```

#  Edit default.rb
```shell
$ /chef-repo/cookbooks/cookbookname/recipes/default.rb
```

#  Upload
```shell
$ knife cookbook upload cookbookname
$ knife cookbook list
```

#  Bootstrap your node
identity file 이용
```shell
$ knife bootstrap AddressIP  -N nodeName--ssh-user root --sudo --identity-file ~/.ssh/my.pem --node-name node1 --run-list 'recipe[cookbookname]'
```
id/pw 이용
```shell
knife bootstrap AddressIP -N nodeName -x userID -P userPassword --sudo
```

# 의존cookbook이 있을경우 berks 로
cookbook 함께 upload 가능
cookbook recipe 폴더에서 
```
berks install
berks upload --ssl-verify=false
```
# recipe 추가
```
chef generate recipe cookbooks/cookbookname recipename
```

# file 추가
```
chef generate file cookbooks/cookbookname filename
```

#attribute 추가
```
chef generate attribute cookbooks/cookbookname default
```

#template 추가
```
chef generate template cookbooks/cookbookname templatename
```
#Knife 
Knife 는 Chef 에서 이용할수 있는 툴임.

# Chef Server 를 Local 에 설치한 경우 해줘야하는 사항
Chef 서버를 직접 구축해서 운영하면 SSL 인증오류로 정상적으로 접근이 안됨.
설치한 서버에서 인증서를 다운받아 접속해보아야함.

1. ssl 파일을 다운받고 
```
knife ssl fetch
```
2. 정상적으로 설치되었는지 확인.
```
knife ssh check
```
3. 리스트 정상적으로 받아오는지 확인
```
knife client list
```

# cookbook의 버전을 확일할때
```
knife cookbook site show cookbookname | grep latest_version
```

# role 파일을 upload

```
knife role from file test.json
```

# 등록 : 등록된 서버의 ssh 키가 등록되어있을경우에동작함 없을 경우 키를 등록하거나 키를 삽입해서 사용해야함.
```
knife bootstrap <client server ip> -x <user> -N <node name>
```
# 등록확인
```
knife node list
```

# node 검색
```
knife search node "fqdn:*"
```
# node 에 레시피 등록
```
knife node run_list add node1 'recipe[hello]'
```
# chef-client 실행 : 원격에서 노드의 클라이언트를 수행
```
knife ssh "fqdn:*" "sudo chef-client"
```