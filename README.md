# 📝 cPanel / WHM Setup & Installation Documentation (Ubuntu)

---

## 1️⃣ Root Access

Ubuntu তে root user ডিফল্টভাবে active থাকে না। তাই root এ ঢুকতে নিচের কমান্ড ব্যবহার করো:

```bash
sudo -i
```

Successful হলে prompt হবে:

```bash
root@server:~#
```

---

## 2️⃣ Hostname Final Check

Hostname ঠিক আছে কিনা যাচাই করো:

```bash
hostname -f
```

Expected output উদাহরণ:

```
server.localdomain.com
```

যদি hostname ভুল থাকে, তাহলে সেট করো:

```bash
hostnamectl set-hostname server.localdomain.com
```

---

## 3️⃣ cPanel Installation

Installation শুরু করার আগে নিশ্চিত হও:

* Internet connection stable আছে
* Server বন্ধ করবে না
* পর্যাপ্ত RAM আছে (কম হলে installation slow হবে)

### Installation Command:

```bash
cd /home
curl -o latest -L https://securedownloads.cpanel.net/latest
bash latest
```

⏳ Installation সময়: 30–60 মিনিট

⚠️ Installation চলাকালে VM/server বন্ধ করবে না।

---

## 4️⃣ Root Password Setup (Important)

WHM login করার জন্য root password প্রয়োজন।

যদি reset করতে চাও:

```bash
sudo passwd root
```

নতুন password সেট করো।

---

## 5️⃣ Firewall / Port Configuration

### WHM Default Port:

```
2087
```

### Firewall Status Check:

```bash
ufw status
```

### Port 2087 Open করো (UFW ব্যবহার করলে):

```bash
ufw allow 2087/tcp
ufw reload
```

### iptables ব্যবহার করলে:

```bash
iptables -I INPUT -p tcp --dport 2087 -j ACCEPT
service iptables save
```

---

## 6️⃣ WHM Login

Browser এ গিয়ে লিখো:

```
https://<server-ip>:2087/
```

### Login Details:

* Username: root
* Password: Root password (Step 4 এ সেট করা)

⚠️ SSL Warning আসলে:
Advanced → Proceed ক্লিক করো

---

## 7️⃣ Common Issues & Fix

| Issue                | Solution                                   |
| -------------------- | ------------------------------------------ |
| The login is invalid | `sudo passwd root` দিয়ে password reset করো |
| Browser SSL Warning  | Advanced → Proceed                         |
| Port not reachable   | Firewall এ port 2087 open আছে কিনা চেক করো |