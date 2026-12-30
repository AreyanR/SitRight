# SitRight

A real-time computer vision app that watches your posture through your webcam and reminds you when you start to slouch. It runs on macOS and Windows.

![A slouching person marked with a red X next to an upright person marked with a green check](media/posture.png)

## How it works

1. **Set your posture.** Sit up straight and press **B**. SitRight saves how tall your face looks to the camera and how high it sits in the frame.
2. **Keep working.** MediaPipe finds your face in each webcam frame, and SitRight compares it to the saved posture.
3. **Get a reminder.** You get a desktop notification if your face drops lower in the frame or gets smaller, which usually means you are sinking or leaning back.

Video is processed on your computer. SitRight never saves or uploads it.

## Design choices

- **Personal reference:** everyone sits differently, so the app compares you to your own good posture and not to a fixed rule.
- **Two signals:** it checks both face height and face position, since slouching can change either one.
- **No false alarms from other people:** if several faces are in view, it follows only the largest one.
- **No notification spam:** reminders are at least 10 seconds apart, and small movements under 30 pixels are ignored.
- **Native notifications:** it uses `osascript` on macOS and `plyer` on Windows.

## Built with

| Tool | Used for |
| --- | --- |
| Python | The app |
| MediaPipe | Face detection |
| OpenCV | Webcam capture and the live video window |
| CustomTkinter | The interface |
| plyer | Windows notifications |

## Install

You need a webcam and Python 3.7 to 3.11.

```bash
git clone https://github.com/AreyanR/SitRight.git
cd SitRight
python -m pip install -r requirements.txt
python main.py
```

On macOS, use `python3` in place of `python`.

## Use it

1. Click **Start Monitoring** and wait for the webcam window to open.
2. Sit up straight and press **B** to save your posture.
3. Leave the webcam window open and get on with your work.
4. Press **Q** in the webcam window to stop.

If you don't see reminders, check that Do Not Disturb or Focus mode is off. On macOS, the first try may fail while the system asks for camera permission. Allow it, then click **Start Monitoring** again.

## What's next

- Shoulder tracking with MediaPipe Pose, for a fuller picture of posture
- Alerts for leaning in too close to the screen
- Sensitivity that adjusts to each camera and seating distance

## Author

Built by Areyan Rastawan. See more at my [portfolio](https://areyanr.github.io/Portfolio) or on [LinkedIn](https://www.linkedin.com/in/areyan-rastawan-bb757a259/).
