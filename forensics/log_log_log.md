# log log log

**Problem:** FORENSICS THAT LOGS AND CLAIM YOUR REWARD FROM KETSOSAD

**Author:** KetSoSad (he deserves as many hugs as 2008/09-issue Zimbabwean banknotes' face values)

## Requirements
- Any Linux shell (I use Kali via WSL)
- A stable network connection
- Mastery of the Find function on your notepad
- A Python compiler if necessary

## How to do it
- Begin the challenge's included instance and **get audit.log**.
<img width="1292" height="136" alt="Screenshot 2026-12-13 215333" src="https://github.com/user-attachments/assets/b108d255-6695-4136-82d4-7f2bdb355226" />

- Using the included IP and port from said instance, **run netcat** on your Linux shell.
- If things somehow go your way, a Q&A session will follow. Open audit.log and follow what the questions tell you.
<img width="1485" height="766" alt="Screenshot 2026-12-13 223050" src="https://github.com/user-attachments/assets/e2fbff08-acc5-4f93-b2c4-1a8adca05a4b" />

- **Question 1: What was the source IP address of the successful SSH login?**

(Answer: **10.81.3.1** - find **"user_login"**, then look for whichever has **"res_success"**; I discovered that line **262** fits both criteria)
<img width="1390" height="596" alt="Screenshot 2026-12-13 223513" src="https://github.com/user-attachments/assets/3f5c1c90-badc-4fbd-935b-b56fe371d43e" />

- **Question 2: Which user account successfully logged in via SSH?**

(Answer: **ubuntu** - also at line **262**)

- **Question 3: What full URL was passed to the wget command?**

(Answer: **http://172.22.85.56:8000/r4ns0m.py** - find either **"wget", "http" or ".py"**, the URL is at line **331**)
<img width="1397" height="597" alt="Screenshot 2026-12-13 223613" src="https://github.com/user-attachments/assets/52d811c2-9554-402f-9ab2-04bcb8b85be2" />

- **Question 4: A malicious Python script was executed. What was the PID of the process that ran it?**

(Answer: **6192** - find **".py"** again, then look for an **EXECVE** with this query; the PID lies within the **syscall** before it at line **348**)
<img width="1395" height="597" alt="Screenshot 2026-12-13 223645" src="https://github.com/user-attachments/assets/5285265c-d138-435e-beaa-178a894b7051" />

- **Question 5: A file on the Desktop was renamed. What were its original and new filenames? (Format: abc.txt,bcd.txt)**

(Answer: **baitapvenha.txt,baitapvenha.txt.locked** - find **".txt"**; these two files are at lines **358 and 359**)
<img width="1392" height="590" alt="Screenshot 2026-12-13 224644" src="https://github.com/user-attachments/assets/e92e680f-01f5-44bc-be45-c69cfdb7b98b" />

- **Question 6: The Python process created another file on the Desktop. What was its filename?**

(Answer: **duahettienday.txt** - find **".txt"** again or just scroll down for a bit; it's at line **364**)
<img width="1393" height="597" alt="Screenshot 2026-12-13 224924" src="https://github.com/user-attachments/assets/584ba9dd-d03c-4cfb-8da1-835e441f53b2" />

- Passing all six questions reveals the flag.
<img width="1055" height="627" alt="Screenshot 2026-12-13 225012" src="https://github.com/user-attachments/assets/832ad6dd-ed4e-4d25-af34-4059404f67d8" />

## The flag in question

```
W1{auditd_log_1s_us3ful_f0r_SOC_r1gh7?}
```

## Note
You can always make a Python script to filter stuff out automatically, though not recommended. Just use your notepad and Ctrl + F more often instead!
