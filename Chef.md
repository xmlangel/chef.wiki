##  Create the cookbook
```shell
$ cd chef-repo
$ mkdir cookbooks 
$ chef generate cookbook cookbooks/cookbookname
```

##  Edit default.rb
```shell
$ /chef-repo/cookbooks/cookbookname/recipes/default.rb
```

##  Upload
```shell
$ knife cookbook upload cookbookname
$ knife cookbook list
```

##  Bootstrap your node
identity file 이용
```shell
$ knife bootstrap AddressIP  -N nodeName--ssh-user root --sudo --identity-file ~/.ssh/my.pem --node-name node1 --run-list 'recipe[cookbookname]'
```
id/pw 이용
```shell
knife bootstrap AddressIP -N nodeName -x userID -P userPassword --sudo
```

## 의존cookbook이 있을경우 berks 로
cookbook 함께 upload 가능
cookbook recipe 폴더에서 
```
berks install
berks upload --ssl-verify=false
```
## recipe 추가
```
chef generate recipe cookbooks/cookbookname recipename
```

## file 추가
```
chef generate file cookbooks/cookbookname filename
```

## attribute 추가
```
chef generate attribute cookbooks/cookbookname default
```

## template 추가
```
chef generate template cookbooks/cookbookname templatename
```
# Knife 
Knife 는 Chef 에서 이용할수 있는 툴임.

## Chef Server 를 Local 에 설치한 경우 해줘야하는 사항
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

## cookbook의 버전을 확일할때
```
knife cookbook site show cookbookname | grep latest_version
```

## role 파일을 upload

```
knife role from file test.json
```

## 등록 : 등록된 서버의 ssh 키가 등록되어있을경우에동작함 없을 경우 키를 등록하거나 키를 삽입해서 사용해야함.
```
knife bootstrap <client server ip> -x <user> -N <node name>
```
## 등록확인
```
knife node list
```

## node 검색
```
knife search node "fqdn:*"
```
## node 에 레시피 등록
```
knife node run_list add node1 'recipe[hello]'
```
## chef-client 실행 : 원격에서 노드의 클라이언트를 수행
```
knife ssh "fqdn:*" "sudo chef-client"
```
## kitchen

Chef에서 사용가능한 툴로 Local 에서 테스트 가능하도록 도와줌.

## 쿡북을 생성하고 
``` shell
chef generate cookbook cookbooks/cookbookname
```

## .kitchen.yml 수정

생성한 폴더를 보면 cookbookname/.kitchen.yml 폴더에 vagrant 환경설정파일이 존재함.

아래와같은 형식으로사용가능.

``` yml
---
driver:
  name: vagrant

provisioner:
  name: chef_zero

platforms:
  - name: ubuntu-14.04
    driver:
      customize:
       memory : 256

suites:
  - name: default
    run_list:
      - recipe[recipe name::default]
    attributes:
```

## list : 현재 상태를 확인 가능함
```shell
kitchen list
```
결과
```
Instance             Driver   Provisioner  Verifier  Transport  Last Action
default-ubuntu-1404  Vagrant  ChefZero     Busser    Ssh        <Not Created>
```
## create :  VM 이생성되고(kitchen.yml 에서 설정한값으로)
```shell
kitchen create
```
결과
```
-----> Starting Kitchen (v1.4.2)
C:/opscode/chefdk/embedded/lib/ruby/gems/2.1.0/gems/httpclient-2.6.0.1/lib/httpclient/webagent-cookie.rb:458: warning: already initialized constant HTTPClient::CookieManager
C:/opscode/chefdk/embedded/lib/ruby/gems/2.1.0/gems/httpclient-2.6.0.1/lib/httpclient/cookie.rb:8: warning: previous definition of CookieManager was here
-----> Creating <default-ubuntu-1404>...
       Bringing machine 'default' up with 'virtualbox' provider...
       ==> default: Importing base box 'opscode-ubuntu-14.04'...
==> default: Matching MAC address for NAT networking...
       ==> default: Setting the name of the VM: kitchen-whatap-agent-oregon-default-ubuntu-1404_default_1458803869963_74332
       ==> default: Clearing any previously set network interfaces...
       ==> default: Preparing network interfaces based on configuration...
           default: Adapter 1: nat
       ==> default: Forwarding ports...
           default: 22 (guest) => 2222 (host) (adapter 1)
       ==> default: Running 'pre-boot' VM customizations...
       ==> default: Booting VM...
       ==> default: Waiting for machine to boot. This may take a few minutes...
           default: SSH address: 127.0.0.1:2222
           default: SSH username: vagrant
           default: SSH auth method: private key
           default:
           default: Vagrant insecure key detected. Vagrant will automatically replace
           default: this with a newly generated keypair for better security.
           default:
           default: Inserting generated public key within guest...
           default: Removing insecure key from the guest if it's present...
           default: Key inserted! Disconnecting and reconnecting using new SSH key...
       ==> default: Machine booted and ready!
       ==> default: Checking for guest additions in VM...
       ==> default: Setting hostname...
       ==> default: Machine not provisioned because `--no-provision` is specified.
       [SSH] Established
       Vagrant instance <default-ubuntu-1404> created.
       Finished creating <default-ubuntu-1404> (0m44.51s).
-----> Kitchen is finished. (0m49.02s)
zlib(finalizer): the stream was freed prematurely.
```
## login : 생성한 VM 에 접속
```
kitchen login
```

## converge : Chef의 파일이 적용됨.
```shell
kitchen converge
```
## destroy : VM이 삭제됨.
```shell
kitchen destroy
```