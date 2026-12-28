<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workshop-dark.svg">
  <img src="assets/workshop-light.svg" alt="Álvaro (Gorebar), Senior Android Engineer" width="100%">
</picture>

I’m Álvaro, a **Senior Android Engineer** with over ten years of experience in native Android development. I work in Kotlin and Java.

I’ve worked on image and PDF editors. One of my favourite problems is making scrolling feel smooth in large documents. If you flick past twenty pages to get to the one you want, the last thing you need is for the app to finish rendering the other nineteen first.

I’ve also built mobile banking apps, developed low-level SDKs and written Android apps that manage telecoms services.

## How I work on Android

I build UIs with **Jetpack Compose** and Material 3 Expressive. In an MVVM setup, I use Kotlin Flow for screen state and coroutines to cancel work that’s no longer needed, like rendering a page you’ve already scrolled past.

I use **Clean Architecture** to keep things like image processing independent of the UI. My usual tools are Koin for dependency injection, Room for local storage and Retrofit for talking to cloud services.

## Selected projects

**U1 Twin for Snapmaker U1** (private)

I built U1 Twin to follow a print from an Android phone. It shows a live 3D view of the print, with controls and status updates in Compose.

The tricky bit was getting the nozzle to move smoothly on screen. The printer sends position updates over a WebSocket only a few times a second. Simply drawing a straight line between two points could cut across a corner. Instead, I use the path in the G-code to work out where the nozzle should be between updates. The tracking runs in Kotlin and OpenGL ES 3 renders the scene.

---

Outside work, I’m into electronics, IoT, AI, cyber security and digital forensics. I’ve also been 3D printing for over 12 years.

[LinkedIn](https://www.linkedin.com/in/alvarobarahonasanchez/)
