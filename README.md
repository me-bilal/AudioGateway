# Audio Gateway

One pair of headphones for several phones and laptops. The device the headphones are connected to
is the gateway: the others send it their sound, and it plays everything together.

<p>
  <img src="docs/laptop.png" height="280" alt="The laptop app playing its own sound and a phone's, with a volume slider, Mute and Priority for each">
  <img src="docs/phone.png" height="280" alt="The phone app, ready to connect to the laptop, with Connect, Send and Receive">
</p>

## Download
- **Laptop:** [AudioGateway.exe](https://github.com/me-bilal/AudioGateway/releases/latest/download/AudioGateway.exe)
  for 64-bit Windows 10 (version 2004 or newer) and Windows 11
- **Phone:** [AudioGateway.apk](https://github.com/me-bilal/AudioGateway/releases/latest/download/AudioGateway.apk)
  for Android 10 or newer

Nothing else has to be installed. Use the same version on all devices.

## Install
- **Laptop:** open `AudioGateway.exe`. Where Windows says it protected the PC, press **More info** and **Run anyway**;
  it says that about programs it does not know yet, and this one is not signed. When the firewall asks, press **Allow**.
- **Phone:** open `AudioGateway.apk` and allow installing from that app. It installs over an older version.

## Connect
1. Open the app on both devices.
2. Phone: press **Connect** and scan the code on the laptop's **Home** page. This is only needed once.
3. When the phone asks to record or cast the screen, choose **entire screen**. Only sound is sent.

From then on, with the app open on both, **Connect** on either one is enough. The sound plays on the device that has the
headphones; the other one sends. Without any headphones, or with headphones on both, the phone sends and the laptop plays.

Two laptops: on one of them open **Devices**, press **Search nearby**, choose the other one and type the code from its
**Home** page.

## Send, Receive and Stop
- The three buttons are on the **Home** page of both apps. **Send** plays this device's sound on the other one, **Receive**
  plays its sound here, whatever headphones are connected. The active one is amber. Pressing the other one turns the
  sound around, and **Stop** ends it on both devices.
- With several saved devices, choose one on the **Devices** page.
- **Sound follows the headphones:** while one device sends to another, connecting wired, USB or Bluetooth headphones to
  the sending device makes that device play instead. Headphones that were connected already do not count, and neither
  does a Bluetooth break of less than 10 seconds. Settings > **Play where headphones are connected** turns this off.
- The first time a device wants the other one's sound, that one asks for a Yes. A phone also shows Android's own question
  before it sends. After sending once, it only pauses while it plays, so it can send again without the question until
  you press Stop. If the phone app is not on the screen, a notification asks instead.

A second laptop or phone joins the same way (up to 8 devices). One device can also send to several devices at once.

## Only in the headphones
- A device that sends turns its own speaker off until you press Stop. The volume keys do not turn it on again while the
  other device plays. To hear the sound on both, turn on **Keep this laptop's speaker on while it sends** (on the phone:
  **Keep this phone's speaker on while it sends**) in Settings.
- When the headphones go away, the other devices' sound waits instead of moving to the speaker. It goes on when they are
  connected again. **Play on this laptop's speaker** plays it at once, and so does pressing Send on the other device.
- When Windows or the phone keeps playing on its speaker although wired or Bluetooth headphones are connected, the app
  switches to them once. You can still choose the speaker by hand afterwards.
- On some phones and laptops, turning the speaker off may also take away the sound to be sent. The app notices this and
  uses another way. Where nothing helps, it says so and leaves the speaker on.

## Volume
- On the laptop: a slider and Mute for each device and for the laptop itself.
- On the phone: a slider and Mute for each other device. Android does not let an app change another
  app's volume, so the phone's own media has a pause/play button instead.
- **Priority:** the others get quieter while that device plays.
- Quick controls: the phone's notification, and the icon next to the clock on Windows.

## Delay and weak connections
- Goal: at most 40 ms for the part this app controls, from capturing the sound to handing it to the headphones.
  On a laptop with a good connection it measured 28 ms, and never more than 29.
- Over Wi-Fi, a hotspot and USB the sound goes in separate packets (UDP), so one lost packet does not hold up the rest;
  each packet also repeats the piece before it. When packets are blocked or too many get lost, the app goes back to
  the ordinary connection (TCP) by itself. Pairing and settings always use the ordinary connection.
- On a weak connection the delay grows until the sound no longer cuts out, up to 1 second, and shrinks again when the
  connection is steady. Expect a few short gaps in the first seconds. The Home page shows the current delay.
- When sound keeps waiting on the sending device, it is compressed to a quarter of its size until the next connection.
- **Always keep the delay short** in Settings never holds more than 40 ms, for videos and games. A weak connection
  can then cut the sound.
- For the best connection use a USB cable (see below) or 5 GHz Wi-Fi close to the router. Disconnect Bluetooth headphones
  from the phone that is sending: Bluetooth and 2.4 GHz Wi-Fi disturb each other.
- The app cannot shorten the rest: Windows' own playback on the sending laptop (about 75 ms with audio enhancements)
  and the headphones. Bluetooth headphones often need 150 to 300 ms; wired ones need far less.
- The Home page shows the total for each device. Settings > **Measure speaker or headphones** checks the last part with
  the microphone; until then the figure comes from Windows or Android.

## Without Wi-Fi
When a USB cable is connected while sending, the app moves to it by itself. The Home page shows which way is used.
- **Hotspot:** connect the laptop to the phone's hotspot. Internet is not needed.
- **USB:** connect a cable and turn on USB tethering on the phone.
- **Bluetooth:** pair the phone and laptop first. On the sending device choose the other one under
  **Add a device** (laptop) or with **Use Bluetooth** (phone), then type its code. The sound is compressed.

## Headphones' microphone for laptop calls
Install VB-CABLE on the laptop, turn on **Headphones' microphone on the laptop** in the phone's Settings, and
choose **CABLE Output** as the microphone in the calling app.

## Security
- Sound is encrypted between the devices (AES-256-GCM, new keys for every connection). Only a device that knows
  the pairing code can connect. Keep the code and the QR code private.
- A new device gets another device's sound only after a Yes there. While connected, the devices tell each other their
  pairing data, encrypted, so that Send and Receive work from both sides.
- **Make a new pairing code** in Settings disconnects everyone and stops the old code from working.
- Devices on the same network can see this device's name while the app is open, but nothing else.

## Limits
- There is a delay on sound sent from another device, and it is longer on a weak connection.
- Phone calls, and apps that block audio capture, cannot be sent from the phone.
- Some Android versions stop sending when the screen locks.

## Options and log
Laptop options: `--compact` compresses for weak Wi-Fi, `--tcp` receives without packets (to compare),
`--port N` uses another port, `--local` accepts only this PC.

Log: `%AppData%\AudioGateway\log.txt`. It shows how each device is connected, once a minute the lost packets
and the buffer, every gap in the sound, and what a sending phone reports: its model and Android version, how its speaker
was turned off, and trouble with its connection.

Other people's work inside the apps, and its licences: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
