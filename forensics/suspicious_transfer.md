#Suspicious Transfer
**Problem:** "We caught something on the network but we can't open it, please help us..."

**Author:** NG_Bao

##Requirements
* Wireshark
* A hex editor
* Knowledge of both these tools
* Being a grammar Nazi

##How to do it
* Unzip this capture file from suspicious_challenge.rar and open it with Wireshark.
* Sort through the protocols first before looking through whatever packets are inside.
* Looks like there's an anomaly in packet 384, in this case a PNG titled "Secret"!
* Get to File, then Export Objects and select the packet's corresponding protocol (HTTP).
* Wireshark will pop up an object list - select and save Secret.png from there.
* Opening it gives you such an error. Hence, run the PNG through your hex editor (I use HxD).
* The "IHDR" section within its bytes is in lowercase, which explains why it's considered corrupted.
* Find any working PNG you have, copy its IHDR section's hex values and paste them onto Secret.png.
* After saving it, boom, there's your flag, with a cat to back it up!

##The flag in question

```
W1{C0ngr4tulat10n!!_Y0U_FouNd_our_FL4g}
```

By the way, whatever you think are uppercase Os are actually zeroes.
