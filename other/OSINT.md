<img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/99587b34-8c4f-45f4-82a2-f198923872f3" /><img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/5dc95e88-e918-4a05-b64c-43226ac8defc" /><img width="1917" height="766" alt="image" src="https://github.com/user-attachments/assets/287e0dc5-e798-46df-947e-0e4c5dea5e9c" /><img width="1118" height="606" alt="image" src="https://github.com/user-attachments/assets/04e97b4c-deae-416f-91c1-fde71b9636ed" /># OSINT challenges
I've been an OSINT expert since 6th grade (no joke) and managed to solve all 5 given challenges for the boys at UIT48.

## Requirements
Lots of geographic, linguistic, pop-culture and recent event knowledge in addition to personal experiences.

## Bad Bunny
**Problem:** Hãy tìm vị trí của người chụp đang đứng chụp tấm ảnh này. Nộp tọa độ theo định dạng W1{kinh độ, vĩ độ} (ví dụ W1{100.10,99.99}), làm tròn đến hai chữ số thập phân.

(Translated: Find where the photo is taken. Submit the coordinates as W1{longitude, latitude} (e.g. W1{100.10,99.99}), rounded up to two decimal units.)

**Author:** winky

<img width="960" height="1280" alt="bad_bunny" src="https://github.com/user-attachments/assets/78cf45b6-9c2c-4361-9cca-dbc8f90146bb" />

**Solution:**
- This **Space Jam Bugs Bunny** statue gives us quite a lot to uncover.
- When you think of **Space Jam**, you must also think of ***the 6'6" guard from North Carolina whose name must never be said***.
- The **Jumpman logo** (on the heart Bugs is holding) and **"JO..."** wording (in the background alongside some shoes) makes things even more evident.
- Another set of clues are **"SHA..."** (most likely Shanghai) and the **Chinese characters for "air"** (get it now?).
- All of these point to a **Jordan store somewhere in Shanghai**. Pull up Google Maps, find the rough coordinates and round them down accordingly.
- Be aware that Google Maps displays the latitude first, whereas the flag format does the opposite.

**Approximate location:**
<img width="1386" height="870" alt="Screenshot 2026-12-14 014309" src="https://github.com/user-attachments/assets/59ca6ca2-ccd0-4d89-a6c4-22900c14c0d8" />

**Flag**: **W1{121.49,31.24}**.

## Bus Stops 1 and 2
**Problem**: Đây là trạm xe buýt nào? Format flag: W1{[a-z0-9_]+}

(Translation: Which bus stop is this? - the flag accepts any character from a-z (lowercase) and 0-9 plus underscores, square brackets and plus signs.)

**Author**: R1muru

**Bus Stop 1**: <img width="2560" height="1920" alt="bus_stop_1" src="https://github.com/user-attachments/assets/79877dba-0956-4cb5-8b3e-700c0c539b7a" />

**Bus Stop 2**: <img width="2560" height="1920" alt="bus_stop_2" src="https://github.com/user-attachments/assets/c93c12bf-769a-418a-a5c8-86903e4b8075" />

**Solution to both**:
- I've commuted on the 50 line ever since getting here and almost always depart from around Gia Định Park.
- The first stop is literally **opposite Phú Nhuận High School** at the end of said park, while the other requires much more work.
- If the signage and green minaret-like structure haven't gotten to you yet, **tree number 607** certainly will.
- Coupled with **architecture characteristic of Thủ Đức** and its immediate surroundings, **Phạm Văn Đồng Boulevard** is where we'll aim for.
- Look up **"607 Phạm Văn Đồng"** on Google Maps, then click on **Transit**. Bus stations closest to this address are...wait for it...
- **Bình Triệu Junction** (Ngã tư Bình Triệu) and **Road No. 20** (Đường số 20) - the latter is our second flag.

**Location**: Right here, opposite Gigamall.
<img width="1392" height="862" alt="Screenshot 2026-12-14 020903" src="https://github.com/user-attachments/assets/09a57e5e-41bb-4719-a8cb-76eacb3d5743" />

**Flags**: **W1{cuoi_cong_vien_gia_dinh}** and **W1{duong_so_20}**.

## Shu Bean challenges
- If you follow the **UIT InSecLab Facebook page** close enough, you'll find that the **NSS-SocialSec 2026** conference in Hangzhou, China featured many among our highest echelons...
- ...accompanied by a **Shu Bean plushie** for some reason. As Hangzhou also hosted the **19th Asian Games** in 2023, the football tournament of which I followed, it'd be in the bag!

**Problem 1**: Me and Shu Bean was on a trip to somewhere, somehow i forgot where we were at, can you find? Flag format: W1{city_scenery}, ex: W1{tokyo_fuji_mountain}.

<img width="4861" height="9248" alt="20261102_130315" src="https://github.com/user-attachments/assets/d9207a8b-0696-4567-bc05-db1c3bb1ac5a" />

**Problem 2**: Walahi, Shu Bean had attended a conference somewhere around the Earth. Shu Bean got the picture to upload to Facebook, but forgot the place for the captions! Can you help Shu Bean?

Flag format: W1{conferencename_city_holdingplace}, ex: W1{ieeerivf2026_hanoi_vin_university}

<img width="2193" height="1501" alt="shu" src="https://github.com/user-attachments/assets/0ad88d2b-5879-4a44-8d7d-2afdc61bfde3" />
<img width="1118" height="606" alt="Screenshot 2026-12-14 023507" src="https://github.com/user-attachments/assets/05932cb0-54e5-4b8e-a85b-f8beb1078aa7" />

**Solution to both**:
- Firstly, Shu Bean is at a wooded wetland resembling mangroves in the Mekong Delta. Hangzhou is known for its many wetlands...
- ...and **Qingshan Lake**, with its bright green water and straight-standing (unlike my spine) trees, clearly stands out! That's our first flag.
- The plushie then finds itself in a conference hall but left quite a gap for us to exploit, reading "...gzhou, China - Nov. 1, 2026"; I'd point to Hangzhou immediately.
- Further digging leads us to NSS-SocialSec 2026's venue, **Grand New Century Hotel**. Slight problem: there are lots in Hangzhou alone, confusing us all.
- This challenge requires quite some trial and error in both the conference name and venue.
- I tried so many different combinations and had a generational crashout in the process before finally getting it all right.

**Location**:
- Qingshan Lake: <img width="1917" height="766" alt="Screenshot 2026-12-14 024617" src="https://github.com/user-attachments/assets/8fd7cdfb-f063-40fa-9802-9ef8100c3178" />
- The hotel: <img width="1917" height="766" alt="Screenshot 2026-12-14 024617" src="https://github.com/user-attachments/assets/ede19d9e-6984-4ad2-9a5e-44c42965da3a" />

**Flags**: **W1{hangzhou_qingshan_lake}** and **W1{nsssocialsec2026_hangzhou_new_century_grand_hotel}**.
