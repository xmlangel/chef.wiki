wget https://github.com/opscode/chef-repo/tarball/master

tar xzvf master

rm master

mv chef-chef-repo-605eeda/ chef-repo

git add .

git commit -m "initial commit"

git push -u origin master
