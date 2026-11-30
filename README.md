<p align="center">
  <img src="banner.svg" alt="Venishree T - Embedded Systems, IoT & AI Developer" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=3500&pause=1800&color=00D4FF&center=true&vCenter=true&width=640&height=40&lines=Blending+Hardware+Precision+with+Software+Innovation" alt="Blending Hardware Precision with Software Innovation" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=venishree1624&label=Profile+Views&color=00d4ff&style=for-the-badge" />
  <a href="mailto:venishree.2006@gmail.com"><img src="https://img.shields.io/badge/EMAIL-0a1a2f?style=for-the-badge&logo=gmail&logoColor=00d4ff" /></a>
  <a href="https://www.linkedin.com/in/venishreet"><img src="https://img.shields.io/badge/LINKEDIN-0a1a2f?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzAwZDRmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B" /></a>
</p>

---

## 👩‍💻 About Me
*A little introduction, the programmer's way.*

```c
#include <stdio.h>

typedef struct {
    char *name;
    char *role;
    char *interests[3];
    char *recharge[4];
    char *motto;
} Engineer;

int main(void) {
    Engineer venishree = {
        .name      = "Venishree T",
        .role      = "Final-year ECE Student | 2027",
        .interests = {"Embedded Systems", "IoT", "AI & ML"},
        .recharge  = {"Listening to music", "Writing poems",
                      "Watching movies", "Classical dancing"},
        .motto     = "Turning code into circuits ⚡"
    };

    printf("Name      : %s\n", venishree.name);
    printf("Role      : %s\n", venishree.role);
    printf("Interests : %s | %s | %s\n",
           venishree.interests[0], venishree.interests[1], venishree.interests[2]);
    printf("Recharge  : %s | %s | %s | %s\n",
           venishree.recharge[0], venishree.recharge[1],
           venishree.recharge[2], venishree.recharge[3]);
    printf("Motto     : %s\n", venishree.motto);
    return 0;
}
```

---

## 🚀 Featured Projects

| 🔐 Secured MQTT Communication | 📡 Network Health & Channel Recommendation | 💧 SumpSense |
|:---|:---|:---|
| Secure MQTT communication system for embedded devices with **Mutual TLS** authentication. Built during my internship at **MEL Systems and Services Ltd**. | Monitors network performance (signal strength, channel usage), detects issues, and recommends the best channel to improve efficiency. | ESP32-based **smart sump water-level monitoring and early-warning system** with real-time telemetry and remote alarm control over Wi-Fi. |
| **Tech:** ESP32 • ESP-IDF • Embedded C • Mosquitto • OpenSSL | **Tech:** ESP32 • C++ • IoT | **Tech:** ESP32 • Ultrasonic Sensor • OLED • Blynk Cloud |
| ![Private](https://img.shields.io/badge/INTERNSHIP_PROJECT-SOURCE_PRIVATE-0a1a2f?style=for-the-badge&logoColor=00d4ff) | [![Repo](https://img.shields.io/badge/REPOSITORY-0a1a2f?style=for-the-badge&logo=github&logoColor=00d4ff)](https://github.com/venishree1624/smart-channel-recommendation-system) [![Wokwi](https://img.shields.io/badge/WOKWI-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTMgNEw4IDIwTDEyIDhMMTYgMjBMMjEgNCIvPjxjaXJjbGUgY3g9IjMiIGN5PSI0IiByPSIyIiBmaWxsPSIjMGExYTJmIi8%2BPGNpcmNsZSBjeD0iOCIgY3k9IjIwIiByPSIyIiBmaWxsPSIjMGExYTJmIi8%2BPGNpcmNsZSBjeD0iMTIiIGN5PSI4IiByPSIyIiBmaWxsPSIjMGExYTJmIi8%2BPGNpcmNsZSBjeD0iMTYiIGN5PSIyMCIgcj0iMiIgZmlsbD0iIzBhMWEyZiIvPjxjaXJjbGUgY3g9IjIxIiBjeT0iNCIgcj0iMiIgZmlsbD0iIzBhMWEyZiIvPjwvc3ZnPg%3D%3D)](https://wokwi.com/projects/456940084448315393) | [![Repo](https://img.shields.io/badge/REPOSITORY-0a1a2f?style=for-the-badge&logo=github&logoColor=00d4ff)](https://github.com/venishree1624/SumpSense) [![Wokwi](https://img.shields.io/badge/WOKWI-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTMgNEw4IDIwTDEyIDhMMTYgMjBMMjEgNCIvPjxjaXJjbGUgY3g9IjMiIGN5PSI0IiByPSIyIiBmaWxsPSIjMGExYTJmIi8%2BPGNpcmNsZSBjeD0iOCIgY3k9IjIwIiByPSIyIiBmaWxsPSIjMGExYTJmIi8%2BPGNpcmNsZSBjeD0iMTIiIGN5PSI4IiByPSIyIiBmaWxsPSIjMGExYTJmIi8%2BPGNpcmNsZSBjeD0iMTYiIGN5PSIyMCIgcj0iMiIgZmlsbD0iIzBhMWEyZiIvPjxjaXJjbGUgY3g9IjIxIiBjeT0iNCIgcj0iMiIgZmlsbD0iIzBhMWEyZiIvPjwvc3ZnPg%3D%3D)](https://wokwi.com/projects/479213498247095297) |

---

## 🛠️ Tech Stack

**Languages**

![C](https://img.shields.io/badge/C-0a1a2f?style=for-the-badge&logo=c&logoColor=00d4ff)
![C++](https://img.shields.io/badge/C++-0a1a2f?style=for-the-badge&logo=cplusplus&logoColor=00d4ff)
![Python](https://img.shields.io/badge/Python-0a1a2f?style=for-the-badge&logo=python&logoColor=00d4ff)

**Hardware & Embedded**

![ESP32](https://img.shields.io/badge/ESP32-0a1a2f?style=for-the-badge&logo=espressif&logoColor=00d4ff)
![Arduino](https://img.shields.io/badge/Arduino-0a1a2f?style=for-the-badge&logo=arduino&logoColor=00d4ff)

**IoT & Protocols**

![MQTT](https://img.shields.io/badge/MQTT-0a1a2f?style=for-the-badge&logo=mqtt&logoColor=00d4ff)
![Wi-Fi](https://img.shields.io/badge/Wi--Fi-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTUgMTIuNTVhMTEgMTEgMCAwIDEgMTQuMDggMCIvPjxwYXRoIGQ9Ik0xLjQyIDlhMTYgMTYgMCAwIDEgMjEuMTYgMCIvPjxwYXRoIGQ9Ik04LjUzIDE2LjExYTYgNiAwIDAgMSA2Ljk1IDAiLz48Y2lyY2xlIGN4PSIxMiIgY3k9IjIwIiByPSIxIiBmaWxsPSIjMDBkNGZmIi8%2BPC9zdmc%2B)
![TLS/SSL](https://img.shields.io/badge/TLS%2FSSL-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3QgeD0iMyIgeT0iMTEiIHdpZHRoPSIxOCIgaGVpZ2h0PSIxMSIgcng9IjIiLz48cGF0aCBkPSJNNyAxMVY3YTUgNSAwIDAgMSAxMCAwdjQiLz48L3N2Zz4%3D)
![ThingSpeak](https://img.shields.io/badge/ThingSpeak-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTMgM3YxOGgxOCIvPjxwYXRoIGQ9Ik03IDE1bDQtNSAzIDMgNS03Ii8%2BPC9zdmc%2B)
![Blynk](https://img.shields.io/badge/Blynk-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3QgeD0iNyIgeT0iMiIgd2lkdGg9IjEwIiBoZWlnaHQ9IjIwIiByeD0iMiIvPjxwYXRoIGQ9Ik0xMSAxOGgyIi8%2BPC9zdmc%2B)

**AI, ML & Data**

![Scikit-learn](https://img.shields.io/badge/scikit--learn-0a1a2f?style=for-the-badge&logo=scikitlearn&logoColor=00d4ff)
![NLP](https://img.shields.io/badge/NLP-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIxIDE1YTIgMiAwIDAgMS0yIDJIN2wtNCA0VjVhMiAyIDAgMCAxIDItMmgxNGEyIDIgMCAwIDEgMiAyeiIvPjxwYXRoIGQ9Ik04IDloOE04IDEzaDUiLz48L3N2Zz4%3D)
![AI Agents](https://img.shields.io/badge/AI_Agents-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3QgeD0iNCIgeT0iOCIgd2lkdGg9IjE2IiBoZWlnaHQ9IjEyIiByeD0iMyIvPjxwYXRoIGQ9Ik0xMiA4VjQiLz48Y2lyY2xlIGN4PSIxMiIgY3k9IjMiIHI9IjEiLz48Y2lyY2xlIGN4PSI5IiBjeT0iMTQiIHI9IjEuMiIgZmlsbD0iIzAwZDRmZiIvPjxjaXJjbGUgY3g9IjE1IiBjeT0iMTQiIHI9IjEuMiIgZmlsbD0iIzAwZDRmZiIvPjwvc3ZnPg%3D%3D)
![RAG](https://img.shields.io/badge/RAG-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPGVsbGlwc2UgY3g9IjExIiBjeT0iNSIgcng9IjciIHJ5PSIzIi8%2BPHBhdGggZD0iTTQgNXYxMGMwIDEuNyAzLjEgMyA3IDMiLz48cGF0aCBkPSJNMTggNXY1Ii8%2BPGNpcmNsZSBjeD0iMTciIGN5PSIxNiIgcj0iMyIvPjxwYXRoIGQ9Ik0xOS4yIDE4LjJMMjIgMjEiLz48L3N2Zz4%3D)
![Power BI](https://img.shields.io/badge/Power_BI-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTUgMjFWMTJNMTIgMjFWNE0xOSAyMVY5Ii8%2BPC9zdmc%2B)

**Tools & Platforms**

![Arduino IDE](https://img.shields.io/badge/Arduino_IDE-0a1a2f?style=for-the-badge&logo=arduino&logoColor=00d4ff)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-0a1a2f?style=for-the-badge&logo=espressif&logoColor=00d4ff)
![KiCad](https://img.shields.io/badge/KiCad-0a1a2f?style=for-the-badge&logo=kicad&logoColor=00d4ff)
![MATLAB](https://img.shields.io/badge/MATLAB-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIgMTlMOSA3bDQgNyAzLTQgNiA5eiIvPjwvc3ZnPg%3D%3D)
![Wokwi](https://img.shields.io/badge/Wokwi-0a1a2f?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBkNGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTMgNEw4IDIwTDEyIDhMMTYgMjBMMjEgNCIvPjxjaXJjbGUgY3g9IjMiIGN5PSI0IiByPSIyIiBmaWxsPSIjMGExYTJmIi8%2BPGNpcmNsZSBjeD0iOCIgY3k9IjIwIiByPSIyIiBmaWxsPSIjMGExYTJmIi8%2BPGNpcmNsZSBjeD0iMTIiIGN5PSI4IiByPSIyIiBmaWxsPSIjMGExYTJmIi8%2BPGNpcmNsZSBjeD0iMTYiIGN5PSIyMCIgcj0iMiIgZmlsbD0iIzBhMWEyZiIvPjxjaXJjbGUgY3g9IjIxIiBjeT0iNCIgcj0iMiIgZmlsbD0iIzBhMWEyZiIvPjwvc3ZnPg%3D%3D)
![GitHub](https://img.shields.io/badge/GitHub-0a1a2f?style=for-the-badge&logo=github&logoColor=00d4ff)
![Google Colab](https://img.shields.io/badge/Google_Colab-0a1a2f?style=for-the-badge&logo=googlecolab&logoColor=00d4ff)
![Kaggle](https://img.shields.io/badge/Kaggle-0a1a2f?style=for-the-badge&logo=kaggle&logoColor=00d4ff)

---

<p align="center"><i>Always learning, Always building. ✨</i></p>
