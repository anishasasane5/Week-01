SCENARIO 1 
Time: 10:05:21 
User: Priya Source 
IP: 192.168.1.45 
Action: Login Status: Successful 
Time: 10:05:21
User: Priya
Source IP: 192.168.1.45
Action: Login
Status: Successful

SCENARIO 2 
Time: 10:07:13 
User: Priya 
Source IP: 192.168.1.45 
Action: Login Status: Failed 
Time: 10:07:13
User: Priya
Source IP: 192.168.1.45
Action: Login
Status: Failed

SCENARIO 3 
Time: 10:08:02 
User: Priya
Source IP: 10.10.10.25 
Action: Login Status: Failed Time: 
Time: 10:08:02
User: Priya
Source IP: 10.10.10.25
Action: Login
Status: Failed

SHORT SCENARIO A SOC Analyst sees the following activity: 
09:15:22 — Rahul — Login — Failed 
09:15:40 — Rahul — Login — Failed 
09:16:03 — Rahul — Login — Successful 
Answer the following: 
1. What looks unusual about this activity?
   There were two failed login attempts followed by a successful login within a short period of time.
2. What information would you want to check?
   Source IP Address,login location,status,User ,how many times login has done by user
3. Does this information alone prove that the account was compromised? Why or why not?
   No. Failed logins can occur because a user enters the wrong password.
   Additional investigation and context are needed to determine whether the account was actually compromised.
   
