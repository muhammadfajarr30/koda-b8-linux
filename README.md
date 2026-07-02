
# Autentikasi SSH menggunakan private key


1. Masuk ke SSH login sebagai root dengan port
```sh
ssh -p 8585 root@10.100.1.60
```

2. Masukkan password 

```sh
root: password
```

3. tambahkan user dengan sesuai dengan nama sendiri
```sh
adduser fajar
```

4. set password 

```sh
passwd: abcd1234
```

5. tambahkan user ke dalam group sudo

```sh
usermod -aG sudo fajar
```

6. install nano dan sudo 

```sh
apt install nano sudo -y
```

7. generate key
```sh
ssh-keygen -t ed25519 -C "fajar"
```

8. copy public key 
```sh
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 8585 fajar@10.100.1.60
```
9. konfigurasi SSH

```sh
sudo nano /etc/ssh/sshd_config
```
ubah konfigurasi
```sh
PermitRootLogin no  
PubkeyAuthentication yes
PasswordAuthentication no
```

10. restart SSH
```sh
sudo systemctl restart ssh
```
