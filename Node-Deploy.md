# Local machine setup

On local machine:

```
sudo apt-get update
sudo apt-get install software-properties-common
sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install ansible
git clone https://github.com/lacchain/besu-network
cd besu-network/
```

Now download Oracle's Java by going to [https://www.oracle.com/java/technologies/javase-jdk11-downloads.html](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) and selecting `Linux x64 Compressed Archive`.

Upload it to the remote server:
```
scp -i yourkey.pem jdk-11.0.11_linux-x64_bin.tar.gz forge@147.182.178.194:
```

# Remote machine setup

```
ssh -i yourkey.pem forge@147.182.178.194
sudo mkdir -p /var/cache/oracle-jdk11-installer-local

sudo ufw allow 60606/tcp
sudo ufw allow 60606/udp
sudo ufw allow 4545/tcp
sudo ufw reload
sudo ufw enable
```

# Back to local machine

```
cd besu-network
cp inventory.example inventory
nano inventory
```

Edit the following under the `[writer]` section:

```
[writer]
147.182.178.194 node_ip=147.182.178.194 password=abc node_name=honduras-lac-node node_email=your@email
```

Back to your local terminal
```
ansible-playbook -i inventory --private-key=./yourkey.pem -u forge site-lacchain-writer.yml
```