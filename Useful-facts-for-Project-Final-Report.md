## Introduction/Overview
- **Project Overview:**
  - Developed Webcam ColorPicker, a tool designed to integrate real-world color data into the gameplay of **"Chromatic Ruins"** by capturing colors through a webcam.
  - The tool enhances player immersion by enabling real-time interactions between the digital game environment and physical surroundings.

- **Research-Creation Challenges:**
  - Seamless integration of real-world color extraction with Unity3D gameplay mechanics.
  - Development of efficient real-time image processing algorithms.
  - Implementation of a unique player-to-device pairing system using UUIDs and QR codes to prevent conflicts when multiple game instances run simultaneously.
  - Robust and secure communication protocols between web and Unity3D.

- **Domain of Research-Creation:**
  - Located at the intersection of interactive digital media, augmented reality gaming, and real-time multimedia computing.

- **Project Scope:**
  - **Within Scope:** Real-time webcam color extraction, UI for camera control, `websocket`-based communication between web and game, QR-based game pairing.
  - **Out of Scope:** Full-scale AR  integration, advanced photo-saving features, comprehensive color palette management within Unity.

## Related Works
- [*Hue (Fiddlesticks Games, 2016)*](https://store.steampowered.com/app/383270/Hue/ ): A puzzle-platform game available on Steam, utilizing color-based gameplay mechanics. Hue inspired the integration of real-world color interactions in gameplay, highlighting creative possibilities in digital color manipulation and immersion.
- [*Color Summarizer Algorithm (Krzywinski, 2021)*](https://mk.bcgsc.ca/color-summarizer/?home)is utilized for efficient color extraction and clustering from images, directly informing the method for summarizing multiple colors from webcam images. [Martin Krzywinski color resources + tools All things Color — tools for understanding, choosing, designing and naming](https://mk.bcgsc.ca/color/)
- [*WebSocket Protocol (Fette & Melnikov, 2011)*](https://www.rfc-editor.org/rfc/rfc6455.html): Standardized communication protocol that enables two-way interactive communication between a browser and a server. It replaced HTTP polling in our project, providing an efficient, real-time solution and avoiding frequent HTTP requests that trigger firewall protections.


- **Synthesis and Positioning:**
  - Unlike the game Hue, which uses predefined colors within gameplay, our project integrates dynamic real-world color data into game mechanics. By leveraging WebSocket technology, we optimized real-time interaction significantly compared to traditional polling methods. The application of the Color Summarizer Algorithm enabled rapid and accurate color processing tailored specifically to interactive gaming needs.our project targets interactive gameplay rather than static AR visualization. Leveraging algorithms similar to Krzywinski (2021), we adapted methodologies specifically for real-time performance constraints inherent in gaming scenarios. Utilizing insights from Unity Engine Networking, the project moved beyond inefficient polling-based communication to implement responsive websocket-based interactions.

## Technological Basis
- **Technical Considerations:**
  - **Frontend Technologies:** `ReactJS` for responsive and interactive user interfaces.
  - **Backend Technologies:** `NextJS` for API handling, `MongoDB` for color and game-room data management.
  - **UUID and QR Codes:** Unique UUID generation for each game instance, concatenated into URLs and encoded into QR codes, facilitating accurate player-to-device pairing.
  - **Networking Protocol:** Transitioned from HTTP polling to `websocket`-based communication for enhanced real-time responsiveness and reduced latency, avoiding potential firewall issues.

- **System Architecture Diagram:**
```mermaid
sequenceDiagram
  participant A as Webcam Input
  participant B as ReactJS Frontend
  participant C as Color Summarizer Algorithm
  participant D as NextJS Backend API & WebSocket Server
  participant E as MongoDB Storage
  participant G as Unity3D Game

  A ->> B: Captures Video Stream
  B ->> C: Sends Frame Data
  C -->> B: Returns Color Summary
  B ->> D: Sends Data (e.g., Color Summary)
  D ->> E: Stores/Retrieves Data
  E -->> D: Data Response
  D -->> G: Sends Data (e.g., via WebSocket)
  G -->> D: Acknowledgment/Updates (if any)
  B -->> D: Establishes WebSocket Connection
  D -->> B: WebSocket Connection Established
```


- **Interactivity Considerations (User Experience):**
  - Real-time feedback via central rectangle crosshair for precise color selection.
  - User-friendly camera switching and robust error handling for diverse device compatibility.
  - Seamless integration of color selection into gameplay, reinforcing immersion and player engagement.

- **Gameplay flow:**
```mermaid
flowchart LR
    A[Game Initialized] -- UUID --> B[URL]
    B -- Generate --> C[QR Code]
    C -- Scan --> D[Color Picker Webapp]
    D -- Capture --> E[Photo]
    E -- Extract --> F[Colors]
    F -- Pick to Send --> G[ Game on PC]
    G -- Apply to Solve --> H[Puzzle]
```

---

## Evaluation and Iteration

### Evaluation Approach
The evaluation strategy for the Webcam ColorPicker project involved multiple iterative user-testing sessions combined with formative usability assessments. We adopted qualitative observation and structured feedback questionnaires to gauge user interaction, ease of use, and real-time responsiveness. Users were tasked with capturing colors from various real-world environments, and we evaluated the accuracy, efficiency, and integration of the extracted colors into the Unity3D gameplay. Quantitative metrics included the latency of color data transmission via WebSocket and accuracy of color summarization algorithms.

### Evaluation Results
Initial evaluations revealed several usability concerns, particularly around camera compatibility across devices and latency issues arising from HTTP polling methods. Feedback indicated a need for smoother integration with gameplay mechanics and reduced latency to maintain immersion. Users also suggested improvements to the accuracy and reliability of color extraction under varying lighting conditions.

### Development Process and Iterative Cycles
Throughout the duration of the course, our project underwent multiple iterative development cycles. Early iterations focused on resolving player-to-device pairing issues using UUID-generated URLs and QR codes, successfully mitigating conflicts from multiple game instances. However, subsequent user testing identified significant latency and firewall issues associated with HTTP polling.

Responding to this feedback, a critical pivot was made toward implementing WebSocket communication. This shift dramatically enhanced real-time responsiveness, validated by subsequent user testing and technical performance metrics. Additionally, iterative enhancements to the color summarization algorithm were informed by feedback indicating initial inaccuracies under diverse lighting scenarios, guided by Krzywinski’s methodologies.

Each iterative cycle was driven by user evaluation feedback and informed by theoretical frameworks, such as Norman's principles of interaction design, leading to consistent UX/UI improvements and optimized performance. The iterative development resulted in robust, engaging gameplay effectively integrating real-world color dynamics.

