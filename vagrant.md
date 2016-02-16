Vagrantfile

<pre>
Vagrant.configure(2) do |config|
  config.vm.box = "opscode-ubuntu-12.04"
  config.vm.box_url = "https://opscode-vm-bento.s3.amazonaws.com/vagrant/opscode_ubuntu-12.04_provisionerless.box"
  config.omnibus.chef_version = :latest
  
  config.vm.provision :chef_client do |chef|
    chef.provisioning_path = "/etc/chef"
	chef.chef_server_url ="https://api.opscode.com/organizations/<org>"
	chef.validation_key_path = ".chef/<org>-validator.pem"
	chef.validation_client_name = "<org>-validator"
	chef.node_name = "vagrantnode01"
  end
end
</pre>

Cookbook 생성
<pre>
knife cookbook upload my_firstcookbook
</pre>
Cookbook을 노드에 추가
<pre>
knife node run_list add vagrantnode01 'recipe[my_firstcookbook]'
</pre>

노드에서 쉐프 클라이언트 실행
<pre>
sudo chef-client
</pre>
