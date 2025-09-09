# 📘 Cisco Router Command Lines (With Khmer Meaning)

## 1. Access Modes
- `enable`  
  👉 ប្តូរ​ពី **User EXEC mode** ទៅជា **Privileged EXEC mode**។  
- `configure terminal` (ឬ `conf t`)  
  👉 ចូលទៅកាន់ **Global Configuration mode** ដើម្បីកំណត់រចនាសម្ព័ន្ធ Router។  
- `exit`  
  👉 ចាកចេញ​ពី mode បច្ចុប្បន្ន ទៅ mode មុន។  
- `end`  
  👉 ចាកចេញ​ពី configuration ទាំងអស់ ហើយត្រឡប់ទៅ **Privileged EXEC mode**។  

---

## 2. Configuration Commands
- `hostname Router1`  
  👉 កំណត់ឈ្មោះ Router (ឧ. Router1)។  
- `interface g0/0`  
  👉 ចូលទៅកាន់ configuration នៃ interface មួយ (ឧ. GigabitEthernet0/0)។  
- `ip address 192.168.1.1 255.255.255.0`  
  👉 ផ្តល់ IP address និង Subnet mask ទៅ interface។  
- `no shutdown`  
  👉 បើក interface (អោយដំណើរការ UP)។  
- `shutdown`  
  👉 បិទ interface (អោយដំណើរការ DOWN)។  

---

## 3. Password Protection
- `enable secret mypass`  
  👉 កំណត់ពាក្យសម្ងាត់សម្រាប់ **Privileged EXEC mode** (encrypted)។  
- `line console 0`  
  👉 កំណត់ការចូលតាម Console។  
- `password mypass`  
  👉 កំណត់ពាក្យសម្ងាត់ Console។  
- `login`  
  👉 អនុញ្ញាតអោយ Login ជាមួយពាក្យសម្ងាត់។  
- `line vty 0 4`  
  👉 កំណត់ការចូលពីចម្ងាយ (Telnet/SSH)។  
- `service password-encryption`  
  👉 អ៊ិនគ្រីបពាក្យសម្ងាត់ទាំងអស់នៅក្នុង running-config។  

---

## 4. Saving & Loading Config
- `copy running-config startup-config`  
  👉 រក្សាទុក configuration បច្ចុប្បន្នទៅ **NVRAM** (មិនបាត់បង់ពេល restart)។  
- `write memory`  
  👉 ដូចគ្នា (short version)។  
- `erase startup-config`  
  👉 លុប configuration ដែលបាន save នៅក្នុង NVRAM។  
- `reload`  
  👉 ចាប់ផ្ដើម Router ឡើងវិញ។  

---

## 5. Routing & Protocols
- `ip route 0.0.0.0 0.0.0.0 192.168.1.254`  
  👉 កំណត់ **Default static route** ទៅ Gateway 192.168.1.254។  
- `router rip`  
  👉 បើកប្រើ RIP Routing Protocol។  
- `network 192.168.1.0`  
  👉 បន្ថែម Network ចូលក្នុង Routing Protocol។  

---

## 6. Troubleshooting & Testing
- `ping 192.168.1.1`  
  👉 សាកល្បងទំនាក់ទំនងទៅឧបករណ៍ផ្សេងទៀត។  
- `traceroute 8.8.8.8`  
  👉 បង្ហាញផ្លូវ (path) ដែល packet ឆ្លងកាត់ដល់គោលដៅ។  
- `show ip interface brief`  
  👉 បង្ហាញ interface ទាំងអស់ជាមួយ IP address និងស្ថានភាព។  
- `show running-config`  
  👉 បង្ហាញ configuration បច្ចុប្បន្ន (RAM)។  
- `show startup-config`  
  👉 បង្ហាញ configuration ដែលបាន save (NVRAM)។  
- `show ip route`  
  👉 បង្ហាញ Routing Table។  
