<p align="center">
  <a href="README.md">English</a> • <b>فارسی</b>
</p>

# راهنمای جامع راه‌اندازی و هاردنینگ سرورهای دبیان و اوبونتو با Ansible
## (Debian & Ubuntu Server Bootstrap & Production Hardening)

این ریپوزیتوری یک ساختار خودکار، امن و تغییرناپذیر (Idempotent) با **Ansible** است که برای تبدیل سرورهای خام **Debian (11 Bullseye / 12 Bookworm)** و **Ubuntu LTS (22.04 / 24.04)** به سرورهای استاندارد، فوق‌العاده امن و آماده بهره‌برداری در سطح پروداکشن طراحی شده است.

این پروژه موفق به کسب شاخص استحکام امنیتی **Hardening Index >= 80** (امتیاز تاییدشده ۸۷+ روی دبیان ۱۲ و اوبونتو) در ممیزی استاندارد **Lynis** شده و دارای سیستم ضد قفل‌شدگی (**Anti-Lockout**) و بازگشت خودکار (**Rollback**) است تا هیچ‌گاه دسترسی شما به سرور قطع نشود.

---

## 🎯 فرآیند کلی کار در یک نگاه (Lifecycle)

مدیریت سرور در این پروژه به **۳ مرحله کاملاً شفاف و مستقل** تقسیم شده است:

```
[سرور خام تازه خریداری‌شده]
         │
         ▼
[مرحله ۱: bootstrap.yml] ──► ورود یک‌باره با پسورد/روت ──► ساخت کاربر ansible-admin + کلید SSH + دسترسی sudo
         │
         ▼
[مرحله ۲: site.yml]      ──► ورود فقط با کلید SSH      ──► هاردنینگ کامل SSH، فایروال nftables، Fail2ban، کرنل و آپدیت خودکار
         │
         ▼
[مرحله ۳: verify.yml]    ──► ممیزی بدون تغییر سیستم    ──► بررسی ۲۰ شاخص امنیتی + تست Lynis (امتیاز بالای ۸۰)
```

---

## 🛠️ پیش‌نیازها روی سیستم شما (Control Node)

این دستورات را روی سیستم خودتان (لینوکس، مک یا WSL ویندوز) اجرا کنید:

1. **نصب پایتون و ابزارهای Ansible:**
   ```bash
   sudo apt update
   sudo apt install -y python3 python3-pip python3-passlib ansible sshpass
   ```
   *(نکته: پکیج `sshpass` فقط برای لاگین اولیه با پسورد در مرحله ۱ نیاز است. پکیج `python3-passlib` توسط انسیبل برای هش کردن امن و سالت‌گذاری پسوردهای کنسول اضطراری استفاده می‌شود).*

2. **تعیین استراتژی کلید SSH (انتخاب یکی از دو حالت):**
   * **حالت ۱: ساخت کلید اختصاصی درون پوشه پروژه (`files/ssh_keys/`):**
     اگر می‌خواهید کلید منحصراً درون پوشه این پروژه باشد:
     ```bash
     mkdir -p files/ssh_keys
     ssh-keygen -t ed25519 -f files/ssh_keys/ansible_admin -C "ansible-admin@bootstrap" -N ""
     chmod 600 files/ssh_keys/ansible_admin
     ```
     *(کلید عمومی `files/ssh_keys/ansible_admin.pub` روی سرورها کپی می‌شود و کلید خصوصی نزد شما می‌ماند).*
   * **حالت ۲: استفاده از کلید استاندارد موجود روی سیستم (`~/.ssh/`):**
     اگر از قبل روی سیستم خود کلید SSH دارید (مثلاً `~/.ssh/id_ed25519` یا `~/.ssh/id_rsa`) و ترجیح می‌دهید کلید جدیدی نسازید:
     - در فایل `inventories/production/group_vars/all/all.yml` مسیر کلید عمومی را به کلید سیستم تغییر دهید:
       ```yaml
       automation_user_ssh_public_key_file: ~/.ssh/id_ed25519.pub
       ```
     - در فایل `ansible.cfg` مسیر کلید خصوصی را مشخص کنید:
       ```ini
       private_key_file = ~/.ssh/id_ed25519
       ```

---

## 🚀 راهنمای سریع استفاده (در ۳ گام)

### گام ۰: تنظیم آدرس IP سرور در اینونتوری پروداکشن

فایل اینونتوری پروداکشن (`inventories/production/hosts.ini`) را باز کنید و آدرس IP سرورهای خود را بنویسید:

```ini
[all]
prod-node-01 ansible_host=203.0.113.10 ansible_port=22
deb-node-01  ansible_host=203.0.113.11 ansible_port=22

[debian_family_servers:children]
ubuntu_servers
debian_servers

[ubuntu_servers]
prod-node-01

[debian_servers]
deb-node-01
```

---

### گام ۱: آماده‌سازی اولیه سرور خام (`bootstrap.yml`)

این مرحله **فقط یک بار** برای هر سرور جدید اجرا می‌شود تا کاربر اختصاصی `ansible-admin` ساخته شده و کلید ادمین روی آن مستقر شود. متناسب با وضعیت دسترسی اولیه‌ای که به سرور خام دارید، یکی از حالت‌های زیر را اجرا کنید:

#### حالت ۱: سرور با کاربر `root` و رمز عبور
اگر سرور خام با دسترسی کاربر root و پسورد تحویل داده شده است:
```bash
ansible-playbook -i inventories/production/hosts.ini bootstrap.yml -u root -k
```
- `-k`: درخواست پسورد SSH کاربر root را مطرح می‌کند (نیازی به `-K` نیست چون root نیازی به sudo ندارد).

#### حالت ۲: سرور با کاربر غیر روت (مانند `ubuntu`، `debian` یا `dev`) و رمز عبور Sudo
اگر سرور با یک کاربر غیر روت تحویل داده شده که برای کارهای ادمین از `sudo` استفاده می‌کند:
```bash
ansible-playbook -i inventories/production/hosts.ini bootstrap.yml -u debian -k -K
```
- `-k`: درخواست پسورد SSH برای لاگین به کاربر اولیه
- `-K`: درخواست پسورد `sudo` برای ارتقای دسترسی به root در حین ساخت کاربر ادمین

#### حالت ۳: سرور ابری (Cloud VPS) با کاربر `root` و کلید SSH سیستم (بدون پسورد)
اگر سرور را در سرویس‌های ابری (Hetzner, DigitalOcean, ArvanCloud و ...) با تزریق کلید SSH سیستم خودتان روی کاربر root ساخته‌اید:
```bash
ansible-playbook -i inventories/production/hosts.ini bootstrap.yml -u root --private-key ~/.ssh/id_ed25519
```

#### حالت ۴: سرور ابری (Cloud VPS) با کاربر غیر روت (مانند `ubuntu` یا `debian`) و کلید SSH سیستم
اگر سرور ابری با کاربر پیش‌فرض غیر روت (مثل ubuntu یا debian در AWS یا دیجیتال‌اوشن) و کلید SSH بدون پسورد ساخته شده است:
```bash
ansible-playbook -i inventories/production/hosts.ini bootstrap.yml -u debian --private-key ~/.ssh/id_ed25519
```

**کاری که مرحله بوت‌استرپ انجام می‌دهد:**
- کاربر اختصاصی و غیر روت `ansible-admin` ایجاد می‌شود.
- کلید عمومی ادمین (بر اساس انتخاب شما در پیش‌نیازها: کلید پوشه یا کلید سیستم) در `~/.ssh/authorized_keys` آن قرار می‌گیرد.
- دسترسی `sudo` بدون نیاز به رمز عبور برای این کاربر فعال می‌شود.

---

### گام ۲: امن‌سازی، به‌روزرسانی و هاردنینگ کامل (`site.yml`)

از این مرحله به بعد، دیگر **هیچ نیازی به پسورد یا کاربر اولیه نیست**؛ انسیبل مستقیماً با کلید SSH کاربر `ansible-admin` متصل می‌شود:

```bash
ansible-playbook -i inventories/production/hosts.ini site.yml
```

**کاری که این مرحله انجام می‌دهد:**
- **به‌روزرسانی پکیج‌ها و ریبوت خودکار (`roles/system`):** اجرای `apt update` و ارتقای کامل بسته‌های سیستم‌عامل (`apt upgrade -y`) برای رفع آسیب‌پذیری‌های امنیتی پکیج‌ها، بررسی وضعیت `/var/run/reboot-required` و ریبوت ایمن و خودکار در صورت نیاز به کرنل جدید.
- **سیستم پایه و محیط هاست (`roles/system`):** تنظیم منطقه زمانی روی UTC، همگام‌سازی ساعت با `systemd-timesyncd`، نصب ابزارهای پایه و پکیج‌های تشخیصی، مدیریت و کنترل ماندگاری لاگ‌های سیستم‌عامل (`journald.conf.d`).
- **محیط امنیتی شبکه (`roles/firewall` - ماژول عمیق ADR-0011):**
  - فایروال بومی nftables با سیاست بستن تمام ترافیک ورودی (`Default Deny`).
  - باز کردن خودکار پورت‌های ورودی مجاز (مانند SSH) و پورت‌های انتقال پیش از ورود به ماژول SSH جهت جلوگیری از هرگونه بن‌بست پورت در زمان مهاجرت پورت.
  - ایزولاسیون مرز کانتینر در زنجیره Forward جهت جلوگیری از نقض سیاست‌های فایروال هاست توسط داکر.
  - سرویس Fail2ban با اکشن پرسرعت `nftables-multiport` متصل به ژورنال سیستم‌عامل و استفاده از Setهای پویا در حافظه کرنل.
- **سرویس SSH تراکنشی (`roles/ssh` - ماژول عمیق ADR-0006):**
  - قرارداد بیانی سطح‌بالا (`ssh_access_policy`) جهت اعلام مقاصد امنیتی بدون نیاز به درگیری با بیش از ۲۵ متغیر خام OpenSSH.
  - کپسوله‌سازی بیس‌لاین رمزنگاری مدرن (Ed25519, ChaCha20-Poly1305, AES-GCM و تبادل کلید پسا-کوانتومی sntrup761).
  - بستن لاگین مستقیم روت و غیرفعال‌سازی احراز هویت با رمز عبور.
  - درج بنر هشدار قانونی در `/etc/issue.net`.
  - **سیستم Anti-Lockout و Rollback:** قبل از ریلود سرویس، صحت دسترسی کلید تست می‌شود؛ در صورت هرگونه خطا، تنظیمات خودکار به قبل بازمی‌گردد.
- **یکپارچگی سیستم و دفاع در برابر نفوذ (`roles/security` - ماژول عمیق ADR-0010):**
  - تنظیم بیانی پارامترهای امنیتی کرنل (`sysctl`) علیه حملات سرریز بافر، ASLR، ptrace، BPF JIT و SYN Flood.
  - حل هوشمند تداخل فورواردینگ کانتینر: فعال‌سازی خودکار پکت‌فورواردینگ در حضور داکر و بستن سخت‌گیرانه آن در حالت عادی.
  - بلک‌لیست خودکار درایورهای پرخطر و منسوخ سیستمی (`usb-storage`, `firewire`, `cramfs`, ...).
  - مدیریت متمرکز و یکپارچه سقف منابع PAM (`limits.d/99-resource-limits.conf`) و مسدودسازی کامل Core Dump.
  - اعمال بهداشت رمز عبور، الگوریتم‌های هشینگ و `UMASK 027` در `/etc/login.defs`.
  - بستن خودکار نشست‌های بیکار شل با اعمال متمرکز متغیر `TMOUT` در `/etc/profile.d/timeout.sh`.
  - محدودسازی مجوزهای فایل گراب به `0600`.
  - فعال‌سازی یکپارچه ماژول کنترل دسترسی اجباری (AppArmor) و پایش سیستمی (Auditd) همراه با اعتبارسنجی خودکار پس از اجرا (Post-flight Assertions).
- **نگهداری خودکار (`roles/updates`):**
  - فعال‌سازی آپدیت‌های امنیتی خودکار اوبونتو (`unattended-upgrades`).
  - جلوگیری از ریبوت‌های ناخواسته در ساعات کاری سرور.
  - اجرای تست آزمایشی (`dry-run`) برای اطمینان از سلامت دیتابیس بسته‌ها.
- **موتور کانتینری آپشنال (`roles/docker` - در صورت فعال‌سازی با `docker_enabled: true`):**
  - نصب Docker CE، containerd و افزونه Compose از مخازن رسمی با دسترسی غیر روت برای کاربر اتوماسیون.
  - مدیریت مستقل پارامترهای روتینگ کرنل (`net.ipv4.ip_forward = 1`) در فایل با اولویت بالا (`/etc/sysctl.d/999-docker-routing.conf`) به شکلی کاملاً خودکفا حتی هنگام اجرای مجزای تگ (`--tags docker` یا `--tags docker,firewall`).

> 💡 **ویژگی تغییرناپذیری (Idempotency):** شما می‌توانید دستور فوق را ده بار پشت سر هم اجرا کنید؛ سیستم بدون تغییر بیهوده و در وضعیت پایدار (`changed=0`) کار را تمام می‌کند.

---

### گام ۳: راستی‌آزمایی و ممیزی امنیتی (`verify.yml`)

برای اطمینان از اینکه همه خط‌مشی‌های امنیتی بدون کم‌وکاست اعمال شده‌اند، این پلی‌بوک ممیزی را اجرا کنید. این پلی‌بوک هیچ تغییری در سیستم ایجاد نمی‌کند و صرفاً وضعیت را اعتبارسنجی می‌کند:

```bash
ansible-playbook -i inventories/production/hosts.ini verify.yml
```

---

### 🔑 نحوه اتصال دستی به سرور پس از اجرای انسیبل

پس از اجرای `site.yml`، ورود با پسورد و ورود کاربر root مسدود است. برای اتصال مستقیم با SSH:

* **اگر از کلید پوشه پروژه استفاده کرده‌اید:**
  ```bash
  ssh -i files/ssh_keys/ansible_admin ansible-admin@<SERVER_IP>
  ```
* **اگر از کلید سیستم خودتان استفاده کرده‌اید:**
  ```bash
  ssh -i ~/.ssh/id_ed25519 ansible-admin@<SERVER_IP>
  ```
*(برای دسترسی به دسترسی کامل روت، دستور `sudo -i` را بدون پسورد اجرا کنید).*

**موارد مورد بررسی (۲۰ آزمون):**
1. فعال بودن منطقه زمانی UTC و سرویس زمانی `systemd-timesyncd`.
2. فعال بودن و مدیریت حجم سرویس `systemd-journald`.
3. اعمال سقف منابع پروسه‌ها و فایل‌های باز (`limits.d`).
4. فعال بودن اسکریپت تایم‌اوت نشست‌های شل (`TMOUT`).
5. فعال بودن سیستم امنیتی AppArmor.
6. فعال بودن سرویس Auditd و بارگذاری کامل قوانین هاردنینگ.
7. فعال بودن فایروال nftables و اعمال خط‌مشی `policy drop` بر ترافیک ورودی.
8. غیرفعال و پاکسازی بودن فایروال قدیمی UFW.
9. فعال بودن محافظت Fail2ban بر روی سرویس SSH.
10. فعال بودن سرویس آپدیت خودکار امنیتی.
11. فعال بودن پروتکل ضد SYN-Flood در sysctl.
12. فعال بودن محدودیت dmesg کرنل.
13. عملکرد صحیح دسترسی بدون پسورد sudo برای `ansible-admin`.
14. **تست خارجی:** رد قطعی لاگین با رمز عبور از شبکه بیرون.
15. **تست خارجی:** رد قطعی لاگین کاربر روت از شبکه بیرون.
16. **ممیزی Lynis:** تطابق شاخص استحکام امنیتی سرور با شرط **Hardening Index >= 80**.

---

## 🛡️ اجرای ممیزی تخصصی Lynis به صورت جداگانه

ابزار ممیزی Lynis به‌صورت یک **Compliance Audit Adapter** درون پلی‌بوک اعتبارسنجی (`verify.yml`) قرار گرفته است تا نقش‌های عملیاتی در `roles/` منحصراً ماژول‌های اعمال وضعیت پایدار باشند. برای اجرای اسکن عمیق امنیتی سرور با Lynis، کافی است تگ `lynis` را در پلی‌بوک ممیزی اجرا کنید:

```bash
ansible-playbook -i inventories/production/hosts.ini verify.yml --tags lynis
```

خروجی امتیاز و جزئیات ممیزی را مستقیماً در ترمینال نمایش می‌دهد:
```text
==========================================================
LYNIS SECURITY AUDIT REPORT SUMMARY
==========================================================
Hardening Index: 80 (Required Target: >= 80)
Total Warnings Count: 0
Total Suggestions Count: 0
Report File: /var/log/lynis-report.dat
Log File: /var/log/lynis.log
==========================================================
PASSED: Lynis Hardening Index 80 meets or exceeds the baseline threshold of 80.
```

---

## ⚙️ شخصی‌سازی متغیرها (تنظیمات شبکه و سرویس‌ها)

تنظیمات هر محیط در فایل `inventories/<env>/group_vars/all/all.yml` قرار دارد:

### ۱. اضافه کردن پورت‌های جدید در فایروال:
برای باز کردن پورت‌های اختصاصی (مثلاً HTTP/HTTPS)، به راحتی آرایه `perimeter_ingress_rules` را گسترش دهید:

```yaml
perimeter_ingress_rules:
  - port: 22
    proto: tcp
    comment: "SSH daemon"
    protect: brute_force

  - port: 80
    proto: tcp
    comment: "Web Server HTTP"

  - port: 443
    proto: tcp
    comment: "Web Server HTTPS"
```

### ۲. تغییر خط‌مشی آپدیت خودکار:
```yaml
maintenance_policy:
  mode: security_only       # گزینه‌ها: security_only | all_updates | disabled
  reboot_enabled: false     # آیا در صورت نیاز سرور خودکار ریبوت شود؟
  reboot_time: "03:30"      # زمان ریبوت شبانه در صورت فعال بودن
```

### ۳. نصب اختیاری داکر و داکر کامپوز (Docker & Docker Compose):
به صورت پیش‌فرض، برای حفظ سبکی و استقلال لایه سیستم‌عامل ([ADR-0005](docs/adr/0005-os-baseline-scope-boundary.md))، داکر غیرفعال است (`docker_enabled: false`).
برای نصب داکر رسمی و ابزارهای آن:

**روش موقت (از طریق خط فرمان):**
```bash
ansible-playbook -i inventories/production/hosts.ini site.yml -e docker_enabled=true
```

**روش دائمی (در فایل `inventories/<env>/group_vars/all/all.yml`):**
```yaml
# فعال‌سازی ماژول اختیاری داکر (ADR-0009)
docker_enabled: true

# کاربرانی که به گروه docker اضافه می‌شوند:
docker_users:
  - ansible-admin

# خط‌مشی لاگ و پایداری سرویس داکر:
docker_log_max_size: "50m"
docker_log_max_file: "3"
docker_live_restore: true
```

### ۴. وایت‌لیست کردن آی‌پی در Fail2ban (جلوگیری از مسدود شدن سیستم مدیریت):
انسیبل به صورت خودکار آی‌پی سیستم مدیریتی متصل‌شده را به عنوان آی‌پی مجاز (`ignoreip`) در Fail2ban ثبت می‌کند تا اجرای آزمون‌های امنیتی یا خطاهای مکرر اتصال هرگز منجر به بن شدن دسترسی شما نشود. علاوه بر این، می‌توانید آی‌پی‌های ثابت دیگری (مانند VPN سازمانی، سرور مانیتورینگ یا آی‌پی ثابت منزل/دفتر) را اضافه کنید:

```yaml
# آی‌پی‌ها یا ساب‌نت‌هایی که نباید هرگز توسط Fail2ban مسدود شوند:
perimeter_ignore_ips:
  - "198.51.100.25"
  - "10.8.0.0/24"
```

### ۵. شخصی‌سازی خط‌مشی یکپارچگی سیستم (System Integrity Policy):
تنظیمات دفاعی سیستم‌عامل در قالب یک قرارداد یکپارچه و خوانا مدیریت می‌شوند:
```yaml
system_integrity_policy:
  profile: hardened           # گزینه‌ها: hardened | strict_cloud | minimal
  exploit_mitigations: true   # مسدودسازی Core dump، محدودیت dmesg، ASLR، ptrace و BPF
  filesystem_protection: true # محافظت از فوت‌پوینت‌های سیستمی و بلک‌لیست پروتکل‌های ناامن
  mandatory_access_control: apparmor # فعال‌سازی و انطباق کامل AppArmor
  audit_compliance: baseline  # هاردنینگ سرویس Auditd با رول‌های کلیدی نظارتی
```

#### 🔒 حل قطعی مشکل دور زدن فایروال توسط داکر (Container Perimeter Isolation):
داکر به طور پیش‌فرض پورت‌های پابلیک‌شده (مانند `-p 8080:80`) را به زنجیره `FORWARD` هدایت می‌کند و فایروال را دور می‌زند. این پروژه با پیکربندی دقیق زنجیره **`forward`** در `/etc/nftables.conf` ([ADR-0009](docs/adr/0009-optional-docker-runtime-and-ufw-isolation.md) و [ADR-0011](docs/adr/0011-native-nftables-and-fail2ban-perimeter-defense.md)) این رخنه امنیتی را به طور بومی مسدود می‌کند:
- تمام پورت‌های کانتینرها از دسترسی مستقیم ترافیک ناخواسته اینترنت مسدود هستند.
- کانتینرها دسترسی کامل خروجی به اینترنت و ارتباط داخلی با یکدیگر را حفظ می‌کنند.
- سرویس‌های درون هاست (مثل Nginx Reverse Proxy روی سرور) به پورت‌های کانتینرها دسترسی کامل دارند.

### ۶. دسترسی اضطراری به کنسول وب ارائه‌دهنده ابری (Ansible Vault):
پس از اعمال هاردنینگ سیستم، ورود از راه دور با پسورد از طریق SSH به کلی مسدود می‌شود. اما سرویس‌دهندگان ابری (مانند **آروان‌کلود، هتزنر، دیجیتال‌اوشن** و ...) در پنل خود کنسول اضطراری وب (Web VNC / Serial Console) ارائه می‌دهند. از آنجا که کنسول وب مرورگر نمی‌تواند از کلید SSH استفاده کند، لاگین در آن نیاز به نام کاربری و پسورد دارد.

شما می‌توانید پسوردهای قدرتمندی برای کاربران `root` و `ansible-admin` تعیین کنید و آن‌ها را با استفاده از **Ansible Vault** به صورت کاملاً رمزنگاری‌شده ذخیره نمایید. انسیبل هنگام اجرا به صورت خودکار هش SHA-512 با سالت امن برای سیستم‌عامل تولید می‌کند و با دستور `no_log: true` مانع از نمایش یا ثبت پسورد در لاگ‌ها می‌شود.

#### مراحل راه‌اندازی و استفاده:
۱. یک فایل رمزنگاری‌شده والت درون پوشه متغیرهای اینونتوری ایجاد کنید:
   ```bash
   ansible-vault create inventories/production/group_vars/all/vault.yml
   ```
۲. پس از تعیین یک پسورد مستر برای والت، در ویرایشگری که باز می‌شود پسوردهای اضطراری خود را بنویسید:
   ```yaml
   emergency_root_password: "SuperSecretRootPassword123!"
   emergency_admin_password: "SuperSecretAdminPassword123!"
   ```
۳. هر زمان نیاز به مشاهده یا تغییر پسوردها داشتید:
   ```bash
   ansible-vault edit inventories/production/group_vars/all/vault.yml
   ```
۴. هنگام اجرای پلی‌بوک‌ها، فلگ `--ask-vault-pass` را اضافه کنید:
   ```bash
   ansible-playbook -i inventories/production/hosts.ini site.yml --ask-vault-pass
   ```
   *(یا در مرحله بوت‌استرپ اولیه: `ansible-playbook -i inventories/production/hosts.ini bootstrap.yml -u root -k --ask-vault-pass`)*

> 💡 **نکته:** برای اینکه هر بار مجبور به وارد کردن پسورد والت نشوید، می‌توانید پسورد والت را در فایل امن `~/.ansible_vault_pass` ذخیره کنید (`chmod 600 ~/.ansible_vault_pass`) و خط `# vault_password_file = ~/.ansible_vault_pass` را در فایل `ansible.cfg` از حالت کامنت خارج نمایید.
> چنانچه فایل `vault.yml` را نسازید، متغیرهای پسورد به صورت پیش‌فرض رشته خالی باقی مانده و سیستم بدون تغییر پسوردها روال عادی خود را طی می‌کند.

---

## 📁 ساختار پوشه‌های مخزن

```text
.
├── ansible.cfg                          # کانفیگ بهینه‌شده انسیبل (ControlMaster, تایم‌اوت‌ها)
├── bootstrap.yml                        # مرحله ۱: ساخت کاربر ادمین و تزریق کلید SSH
├── site.yml                             # مرحله ۲: پلی‌بوک اصلی هاردنینگ و کانفیگ عملیاتی
├── verify.yml                           # مرحله ۳: پلی‌بوک مستقل ممیزی ۲۰ گانه امنیتی
├── inventories/
│   ├── test/                            # موجودی و متغیرهای سرورهای تست
│   └── production/                      # موجودی و متغیرهای سرورهای پروداکشن
├── files/ssh_keys/                      # محل قرارگیری کلیدهای SSH اختصاصی
├── docs/adr/                            # اسناد تصمیم‌گیری معماری (ADR 0001 تا 0011)
├── GLOSSARY.md                          # واژه‌نامه تخصصی دامنه پروژه
└── roles/
    ├── bootstrap/                       # آماده‌سازی اولیه کاربر و دسترسی sudo
    ├── system/                          # بهداشت پایه، ساعت و تایم‌زون، بسته‌های ضروری
    ├── ssh/                             # هاردنینگ تراکنشی SSH و بنر قانونی
    ├── firewall/                        # محیط امنیتی شبکه (nftables + Fail2ban + ایزوله‌سازی کانتینرها)
    ├── security/                        # ماژول یکپارچگی سیستم و دفاع هسته (Sysctl + AppArmor + Auditd)
    ├── updates/                         # خط‌مشی نگهداری و پچ‌های خودکار
    └── docker/                          # ماژول اختیاری Docker CE و Docker Compose
```

---

## 📚 اسناد معماری (ADRs)

تمام تصمیمات فنی این پروژه بر پایه دلایل مستند معماری اتخاذ شده‌اند:
- [ADR-0001: تفکیک فاز بوت‌استرپ از فاز عملیات مداوم](docs/adr/0001-two-phase-bootstrap-and-operations-separation.md)
- [ADR-0002: استفاده از UFW و Fail2ban برای امنیت مرز شبکه (منسوخ با ADR-0011)](docs/adr/0002-ufw-and-fail2ban-for-network-perimeter-security.md)
- [ADR-0003: هاردنینگ عمل‌گرایانه در برابر استانداردهای شکننده CIS](docs/adr/0003-pragmatic-hardening-over-strict-cis.md)
- [ADR-0004: ساختار ماژولار رول‌های انسیبل](docs/adr/0004-modular-role-architecture.md)
- [ADR-0005: محدودیت دامنه به لایه سیستم‌عامل](docs/adr/0005-os-baseline-scope-boundary.md)
- [ADR-0006: هاردنینگ تراکنشی SSH همراه با سیستم رول‌بک خودکار](docs/adr/0006-transactional-ssh-access-hardening.md)
- [ADR-0007: معماری ماژول یکپارچه مرز شبکه (منسوخ با ADR-0011)](docs/adr/0007-unified-perimeter-defense-module.md)
- [ADR-0008: معماری ماژول خط‌مشی نگهداری خودکار (Autonomous Maintenance)](docs/adr/0008-autonomous-maintenance-policy-module.md)
- [ADR-0009: ماژول اختیاری اجرای کانتینر و ایزوله‌سازی مرز فایروال](docs/adr/0009-optional-docker-runtime-and-ufw-isolation.md)
- [ADR-0010: معماری ماژول یکپارچگی سیستم و دفاع در برابر آسیب‌پذیری‌ها (System Integrity & Exploit Defense)](docs/adr/0010-system-integrity-and-exploit-defense-module.md)
- [ADR-0011: معماری دفاع مرزی بومی با nftables و Fail2ban](docs/adr/0011-native-nftables-and-fail2ban-perimeter-defense.md)
