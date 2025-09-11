## Paper Info
Name: DTUMOS, digital twin for large-scale urban mobility operating system
<br/>Access: [Paper Link](https://www.nature.com/articles/s41598-023-32326-9)
<br/>Authors: Hyeokju Yeon, Taebum Eom, Kitae Jang, Jiho Yeo

## Literature Review
### Overview
DTUMOS is a simulation framework/engine for large-scale urban mobility systems, making use of digital twins. It uses real-world mobility data (taxi data, smart card data, road sensor data). It has dispatch & vehicle routing algorithms and can output performance/visual stats. It can simulate 20000+ vehicles and 400000+ daily requests, outperforming systems like Amodeus by 2x the speed. DTUMOS has been implemented on Seoul, NYC and Chicago.

### ETA Model
A big innovation is the ETA model, which uses CatBoost and achieves >100x faster compute when compared to certain APIs, while still maintaining comparable accuracy (4.94 mins for DTUMOS vs 7.10-7.27 mins for APIs).

### Critique
From my brief understanding, DTUMOS seems incredibly useful, especially when compared to other DT simulation systems. The authors were able to use DTUMOS to discover that there was a shortage of taxis in Seoul due to the effects COVID-19 had had on the taxi industry - they discovered the low supply resulted in a 76.78% call failure rate during late-night hours, and found that there needed to be a 50% increase in taxis to stabilize this. As Dr. Jiho mentioned in our first meeting, there are plans to integrate with public transportation systems, which will prove to be extremely beneficial to DTUMOS' usefulness and applicability. Another thing I noticed is that DTUMOS seems to use FIFO dispatch when dealing with large-scale systems, which, upon my limited research, could lead to significant performance constraints. 