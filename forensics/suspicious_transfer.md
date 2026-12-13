# Suspicious Transfer
**Problem:** "We caught something on the network but we can't open it, please help us..."

**Author:** NG_Bao

## Requirements
- Wireshark
- A hex editor
- Knowledge of both these tools
- Being a grammar Nazi

## How to do it
- Unzip the included **capture file** from **suspicious_challenge.rar** and open it with Wireshark.
<img width="510" height="122" alt="Screenshot 2026-12-13 194825" src="https://github.com/user-attachments/assets/d4bb2703-12b9-45c8-b5cc-d5a9dd2dea1b" />
<img width="1056" height="247" alt="Screenshot 2026-12-13 194724" src="https://github.com/user-attachments/assets/00073d28-9c0d-4e05-91e3-fffbcc07af92" />

- Looks like there's an anomaly in packet **384**, in this case **a PNG titled "Secret"**!
<img width="1917" height="710" alt="Screenshot 2026-12-13 195616" src="https://github.com/user-attachments/assets/3d23477e-7797-443f-be3d-23914b57f205" />

- Get to **File**, then **Export Objects** and select the packet's corresponding **protocol (HTTP)**.
<img width="576" height="751" alt="Screenshot 2026-12-13 195721" src="https://github.com/user-attachments/assets/f0dad9fb-3b61-4f45-8014-43b8476498a5" />

- A so-called **object list** will pop up - **select and save** Secret.png from there.
<img width="941" height="691" alt="Screenshot 2026-12-13 200121" src="https://github.com/user-attachments/assets/6f006b74-8e03-43e3-9aa5-c914bbae90f5" />

- Opening it gives you such an error. Hence, **run the PNG through your hex editor** (I use HxD).
<img width="612" height="318" alt="Screenshot 2026-12-13 200150" src="https://github.com/user-attachments/assets/43255713-44fb-4234-b7c9-b810601b3084" />
<img width="885" height="410" alt="Screenshot 2026-12-13 200300" src="https://github.com/user-attachments/assets/1f840d98-8de1-4715-998d-c792d36c35fa" />

- The **"IHDR" section** within its bytes is in lowercase, which explains why it's considered corrupted.
<img width="775" height="676" alt="Screenshot 2026-12-13 200523" src="https://github.com/user-attachments/assets/375131ad-af27-438e-8082-23c4405f8a45" />
<img width="775" height="667" alt="Screenshot 2026-12-13 200512" src="https://github.com/user-attachments/assets/c1fcf48d-b777-4123-8777-bda202823baf" />

- **Find any working PNG** you have, **copy its IHDR's hex values and paste** them onto Secret.png.
<img width="1421" height="667" alt="Screenshot 2026-12-13 200820" src="https://github.com/user-attachments/assets/39ec1b4c-c559-495f-bda8-f2235d29ced8" />

- The new bytes will turn red. After saving it, boom, there's your flag!
<img width="775" height="668" alt="Screenshot 2026-12-13 200939" src="https://github.com/user-attachments/assets/186a64aa-f3d8-49e4-8ba1-73a90b8ed4aa" />
<img width="474" height="496" alt="Secret" src="https://github.com/user-attachments/assets/862e7d8d-68de-4018-a73a-4c607f562317" />

## The flag in question

```
W1{C0ngr4tulat10n!!_Y0U_FouNd_our_FL4g}
```

## Notes
- For best results, sort through the protocols first before looking through whatever packets are inside.
- Don't edit Secret.png's IHDR section from your notepad. I tried and the aforementioned error was still there.
- Whatever you think are uppercase Os are actually zeroes.
