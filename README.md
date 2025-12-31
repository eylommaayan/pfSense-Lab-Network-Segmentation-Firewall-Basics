<img width="754" height="718" alt="image" src="https://github.com/user-attachments/assets/69199421-6e26-46ab-9a21-2ee2993d5ab4" /># -pfSense-Lab-Network-Segmentation-Firewall-Basics
להקים Firewall pfSense בסביבת מעבדה, ליצור רשת פנימית מבודדת (LAN/DMZ), לחבר אליה מחשב Windows, ולאמת תקשורת בסיסית (Ping + GUI).  ⚠️ זו מעבדת רשת, לא חיבור Wi-Fi אמיתי.
🧠 מה בעצם בניתי?

בניית תרחיש קלאסי של אבטחת מידע:

[ Internet ]
     |
   (WAN)
 [ pfSense ]
     |
   (LAN / OPT1)
     |
 [ Windows VM ]


pfSense = Firewall / Router

Windows VM = מחשב פנימי

חיבור ביניהם = LAN Segment (רשת מבודדת)

🧩 רכיבי המעבדה
מכונות וירטואליות

pfSense (Firewall)

Windows 10 x64 (Client)

תוכנה

VMware Workstation

pfSense 2.4.5

🔧 שלב 1 – הגדרת רשת ב-VMware



<img width="748" height="731" alt="image" src="https://github.com/user-attachments/assets/1de4f115-ac86-4e78-91ff-47b4f7cd298f" />


pfSense

הוגדרו 3 כרטיסי רשת:

Interface	Purpose	VMware Mode
WAN	יציאה החוצה	NAT
LAN	רשת פנימית	LAN Segment
OPT1	DMZ / רשת ניסוי	LAN Segment

📌 LAN Segment = רשת פנימית מבודדת בין מכונות
📌 אין כאן Wi-Fi, אין Router ביתי

Windows VM

כרטיס רשת אחד בלבד

חובר ל־אותו LAN Segment כמו OPT1 של pfSense

🔧 שלב 2 – הגדרת pfSense (Console)

<img width="833" height="521" alt="image" src="https://github.com/user-attachments/assets/5c1ea37d-5183-4cc4-81b6-5ad9f18eeddb" />

<img width="793" height="268" alt="image" src="https://github.com/user-attachments/assets/363296f0-18a4-4b49-8ffa-60f01f2b075c" />


<img width="840" height="467" alt="image" src="https://github.com/user-attachments/assets/4e967204-33eb-44d5-8f57-a0b6e2b76bfd" />

<img width="671" height="176" alt="image" src="https://github.com/user-attachments/assets/a989ab49-e8b1-49bb-94db-eb496d049ca9" />

<img width="759" height="272" alt="image" src="https://github.com/user-attachments/assets/1691b945-626b-493b-a63c-43534dd5fb68" />

<img width="653" height="256" alt="image" src="https://github.com/user-attachments/assets/eaa08507-8454-40d4-98bd-b31b79da5543" />






ב־pfSense בוצעה הגדרת IP ידנית ל־OPT1:

IP Address:      172.16.50.1
Subnet Mask:     /24 (255.255.255.0)
DHCP:            Enabled
DHCP Range:      172.16.50.100 – 172.16.50.200

<img width="753" height="477" alt="image" src="https://github.com/user-attachments/assets/bba60403-a087-4398-bd6a-3ef4bb68c562" />

<img width="712" height="176" alt="image" src="https://github.com/user-attachments/assets/7b5c20ff-4dbb-48ad-9f78-1b9f79e28290" />


<img width="826" height="427" alt="image" src="https://github.com/user-attachments/assets/aac314e4-f8d1-4eff-b186-4ed6e4d5e4bc" />




📌 למה 172.16.50.1?
כי זו כתובת פרטית (RFC1918) שמתאימה לרשת פנימית / מעבדה.

🔧 שלב 3 – הגדרת Windows (Client)

ב־Windows הוגדרה כתובת IP סטטית:

IP Address:      172.16.50.23
Subnet Mask:     255.255.255.0
Default Gateway: 172.16.50.1
DNS Preferred:   172.16.50.1
DNS Alternate:   8.8.8.8


📌 Default Gateway = pfSense

<img width="414" height="201" alt="image" src="https://github.com/user-attachments/assets/8abdb698-49bd-403d-8cb6-37964e3bf8df" />


<img width="522" height="736" alt="image" src="https://github.com/user-attachments/assets/75801fd4-b122-41e4-a1af-f9d9847c36c3" />

📌 זה אומר: כל תעבורה יוצאת → עוברת דרך הפיירוול

🔍 שלב 4 – בדיקות תקשורת
בדיקת IP
ipconfig

<img width="855" height="564" alt="image" src="https://github.com/user-attachments/assets/cb399448-32f5-4314-a495-15de6371b60f" />



✔️ התקבלה כתובת מהרשת 172.16.50.0/24

בדיקת תקשורת מול pfSense
ping 172.16.50.1


✔️ Reply OK
✔️ חיבור תקין בין Client ל-Firewall

🌐 שלב 5 – כניסה ל-pfSense GUI

⚠️ חשוב מאוד
לא צריך אינטרנט בשביל זה.

הכתובת:

http://172.16.50.1

<img width="838" height="589" alt="image" src="https://github.com/user-attachments/assets/e79ce4a2-b346-4868-a2ac-37d1a634c708" />


זה:

חיבור מקומי (LAN)

כמו להיכנס ל־192.168.1.1 בבית

אם זה לא נטען:

בדוק Firewall Rules ב-pfSense

ודא ש־OPT1 מאופשר

ודא Allow HTTP/HTTPS from LAN

❓ למה Windows מראה “No Internet”?

כי:

✔️ אתה מחובר לרשת פנימית
❌ לא הגדרת NAT/Rules ליציאה החוצה

וזה מצוין למעבדת אבטחה.

🔐 למה זה חשוב בסייבר?

מה שאתה לומד פה זה בסיס של:

Network Segmentation

DMZ

Firewall Rules

Default Gateway

Trust Zones

Zero Trust Networks

SOC / Blue Team

Penetration Testing Labs

זה בדיוק איך רשתות אמיתיות בנויות.
