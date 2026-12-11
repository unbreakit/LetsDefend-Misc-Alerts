# LetsDefend Alert: Miscellaneous Alerts

## EDR Freeze Attempt

This alert was generated due to an EDR tampering attempt. Sometimes bad actors will attempt to tamper with EDR functionality in order to remain undetected. 
<img width="1415" height="593" alt="Screenshot 2026-12-10 180353" src="https://github.com/user-attachments/assets/21d34123-a7b5-4490-a5be-6fdc88bb9c12" />

It looks like the L1 looked into this alert a little bit and noticed some brute force activity.  Let's verify.

<img width="1235" height="322" alt="Screenshot 2026-12-10 180801" src="https://github.com/user-attachments/assets/b0498d04-99d8-492f-9919-aa862cb89048" />

There's a bunch of failed login attempts from 212.8.243.56 on port 3389 (RDP) and one successful one so this person did get access.

<img width="1235" height="322" alt="Screenshot 2026-12-10 180801" src="https://github.com/user-attachments/assets/3e4de9d3-4ff1-450d-8c7e-70b08443426e" />

<img width="917" height="392" alt="Screenshot 2026-12-10 181336" src="https://github.com/user-attachments/assets/a56876e1-efdb-4b4a-8934-d52dd9040019" />

This needs some more work.  Look at the hosts powershell history.
