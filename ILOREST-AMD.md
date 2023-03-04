https://github.com/HewlettPackard/python-redfish-utility/releases/tag/3.2.2
 
C:\Users\nzamanie\OneDrive - Advanced Micro Devices Inc\Documents\Lab B600\02-PASLT\HPE\ILOREST
 
# dpkg -i ilorest-3.2.2-4_amd64.deb
 
**SAVE BIOS CONFIG**
ilorest --nocache save --selector=Bios. -f /home/amd/ILOREST/dl380G10P.json 
will save the BIOS settings
 
ilorest --nocache  load --selector=Bios. -f /home/amd/ILOREST/dl380G10P.json 
Will write the BIOS setting
 
 
sudo ilorest login [{IP ADDR} -u admin -p amd123 --nocache save --selector=Bios. -f /home/amd/ILOREST/dl380G10P.json 
