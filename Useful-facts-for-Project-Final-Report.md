## Introduction/Overview
- **Project Overview:**
  - Developed Webcam ColorPicker, a tool designed to integrate real-world color data into the gameplay of "Chromatic Ruins" by capturing colors through a webcam.
  - The tool enhances player immersion by enabling real-time interactions between the digital game environment and physical surroundings.

- **Research-Creation Challenges:**
  - Seamless integration of real-world color extraction with Unity3D gameplay mechanics.
  - Development of efficient real-time image processing algorithms.
  - Robust and secure communication protocols between web and Unity3D.

- **Domain of Research-Creation:**
  - Located at the intersection of interactive digital media, augmented reality gaming, and real-time multimedia computing.

- **Project Scope:**
  - **Within Scope:** Real-time webcam color extraction, UI for camera control, websocket-based communication between web and game, QR-based game pairing.
  - **Out of Scope:** Full-scale AR  integration, advanced photo-saving features, comprehensive color palette management within Unity.

## Related Works
- **Cheng et al. (2017)** developed an AR-based color selection tool for interior design that uses real-time color extraction from mobile cameras, highlighting similarities in AR integration and real-time color analysis.
- [**Color Summarizer Algorithm (Krzywinski, 2021)**](https://mk.bcgsc.ca/color-summarizer/?home)is utilized for efficient color extraction and clustering from images, directly informing the method for summarizing multiple colors from webcam images. [Martin Krzywinski color resources + tools All things Color — tools for understanding, choosing, designing and naming](https://mk.bcgsc.ca/color/)


- **Synthesis and Positioning:**
  - Unlike Cheng et al. (2017), our project targets interactive gameplay rather than static AR visualization. Leveraging algorithms similar to Krzywinski (2021), we adapted methodologies specifically for real-time performance constraints inherent in gaming scenarios. Utilizing insights from Unity Engine Networking, the project moved beyond inefficient polling-based communication to implement responsive websocket-based interactions.

## Technological Basis
- **Technical Considerations:**
  - **Frontend Technologies:** ReactJS for responsive and interactive user interfaces.
  - **Backend Technologies:** NextJS for API handling, MongoDB for color and game-room data management.
  - **Networking Protocol:** Transitioned from HTTP polling to websocket-based communication for enhanced real-time responsiveness and reduced latency, avoiding potential firewall issues.

- **System Architecture (Simplified Diagram):**
```
Webcam Input → ReactJS UI → NextJS Backend (MongoDB storage)
   ↘︎                              ↘︎
Color Extraction (Color Summarizer Algorithm) → Socket.io → Unity3D Game
```

- **Interactivity Considerations (User Experience):**
  - Real-time feedback via central rectangle crosshair for precise color selection.
  - User-friendly camera switching and robust error handling for diverse device compatibility.
  - Seamless integration of color selection into gameplay, reinforcing immersion and player engagement.

---