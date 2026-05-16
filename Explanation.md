# SOC Simulation — Splunk SIEM Qurulması və İnteqrasiyaları

## Layihə haqqında
Bu layihədə real SOC mühitini simulyasiya edərək Splunk 
Enterprise server qurulmuş, müxtəlif log mənbələri 
inteqrasiya edilmiş və təhlükəsizlik dashboardları 
yaradılmışdır.

## Arxitektura
- **Splunk Enterprise** — Mərkəzi SIEM server (Cloud)
- **Universal Forwarder** — Linux sistem logları və 
  Nginx web loglarının toplanması
- **AbuseIPDB** — Şübhəli IP-lərin reputasiya yoxlaması
- **VirusTotal** — Web loglardakı IP-lərin analizi
- **Gmail & Telegram** — Real-time alert bildirişləri
- **Splunk Mobile App** — Mobil monitorinq

## Aşkarlanan Təhdidlər
- Failed SSH Login cəhdlərinin izlənməsi
- Invalid user login cəhdlərinin analizi
- Malicious URL/path giriş cəhdləri (ModSecurity)
- Şübhəli 403/404 sorğuları — scanning və 
  reconnaissance fəaliyyətləri
- Gobuster, Nikto, Dirbuster user-agent-ləri ilə 
  edilən malicious scan-ların aşkarlanması
- Yeni və silinən Linux istifadəçilərinin izlənməsi

## İstifadə Olunan Texnologiyalar
- Splunk Enterprise + Universal Forwarder
- SPL (Search Processing Language) sorğuları
- Regex ilə log parsing
- AbuseIPDB API + VirusTotal API inteqrasiyası
- Gmail SMTP + Telegram Bot API
- Linux (Ubuntu), Nginx

## Nəticə
Layihə real SOC mühitinin əsas funksiyalarını 
uğurla simulyasiya etdi: log toplama, analiz, 
threat intelligence inteqrasiyası və avtomatik 
alert sistemi quruldu.

## Sertifikat
Code Academy — Kibertəhlükəsizlik (97/100 GPA, High Honor)
