<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NR Proxy – Privacy Policy</title>
<style>
  :root { color-scheme: light dark; }
  body { font-family: -apple-system, "Segoe UI", Roboto, Arial, sans-serif; line-height: 1.6; max-width: 820px; margin: 0 auto; padding: 24px 18px 60px; }
  h1 { font-size: 1.8rem; margin-bottom: 0; }
  h2 { margin-top: 2rem; font-size: 1.25rem; border-bottom: 1px solid #8884; padding-bottom: 4px; }
  .muted { opacity: .7; }
  table { border-collapse: collapse; width: 100%; font-size: .95rem; }
  td, th { border: 1px solid #8886; padding: 8px; text-align: left; vertical-align: top; }
  code { background: #8882; padding: 1px 5px; border-radius: 4px; }
</style>
</head>
<body>
<h1>NR Proxy – Privacy Policy</h1>
<p class="muted">Last updated: December 22, 2026</p>

<p>NR Proxy ("the app", "we") lets you route your phone's internet traffic through a proxy server that <strong>you</strong> provide. This policy explains what the app stores on your device, what it sends to other services, and the choices you have.</p>

<h2>1. Summary</h2>
<ul>
  <li>We do not run proxy servers, do not require an account, and do not sell your data.</li>
  <li>Your proxy profiles (including the username and password you enter) stay on your device. We never receive them.</li>
  <li>The app does not read, log or store the content of your traffic.</li>
  <li>A few optional features contact third-party services. They are listed in section 4.</li>
</ul>

<h2>2. Information stored on your device only</h2>
<ul>
  <li><strong>Proxy profiles:</strong> name, server address, port, protocol, and the username and password you enter. They are used only to connect to your proxy.</li>
  <li><strong>Settings:</strong> your choices such as theme, language, routing mode, selected apps and switches.</li>
  <li><strong>Connection list and logs:</strong> a short list of recent connections (destination address, port, status, bytes, and the app that made the connection) and a log of app events. They are kept on the device, are used to show the Logging screen, and can be cleared there. Passwords are never written to the log.</li>
  <li><strong>Data usage per app and per day:</strong> counters of bytes sent and received for the last 30 days, kept on the device and shown on the Logging screen. You can delete them with "Clear usage history".</li>
  <li><strong>Google account (optional):</strong> if you choose to sign in with Google, your name, email address and profile picture URL are saved on the device. They are not uploaded to our servers.</li>
  <li><strong>Exit country of a proxy:</strong> remembered on the device to show a flag next to your saved profiles.</li>
</ul>
<p>The app's backup is switched off, so this data is not copied to cloud backups.</p>

<h2>3. How the VPN service is used</h2>
<p>The app uses Android's <code>VpnService</code> only to send your phone's traffic to the proxy server you configured. Traffic goes to that server and nowhere else. We do not inspect, record, modify, or sell the content of your traffic, and we do not use the VPN to change or replace ads. You choose which apps use the proxy on the Routing screen. When you connect for the first time, Android asks for your permission.</p>
<p>The proxy server you choose can see the traffic you send through it. Its operator's own privacy policy applies.</p>

<h2>4. Services the app contacts</h2>
<table>
<tr><th>Service</th><th>When</th><th>What it can see</th></tr>
<tr><td>IP and location lookup services (<code>ipwho.is</code>, <code>api.ip.sb</code>, <code>ipapi.co</code>)</td><td>After you connect, to show the exit country, city, provider and timezone</td><td>The request is sent through your proxy, so they see the proxy's IP address, not your real IP address or any device identifier.</td></tr>
<tr><td>IP address service (<code>api.ipify.org</code>)</td><td>Only when you tap "Run test" in the Leak test</td><td>Your real IP address, to compare it with the proxy IP.</td></tr>
<tr><td>Cloudflare speed test (<code>speed.cloudflare.com</code>)</td><td>Only when you start the Internet speed test (uses up to about 30 MB of data)</td><td>Your IP address and the test traffic. This measures your normal connection, not the proxy.</td></tr>
<tr><td>Google AdMob</td><td>When ads are shown</td><td>Advertising ID, IP address, device and app information, as described in Google's policies. You can manage consent in Settings &gt; Privacy options and reset your Advertising ID in Android settings.</td></tr>
<tr><td>Google Sign-In (optional)</td><td>Only if you sign in</td><td>Handled by Google under Google's privacy policy.</td></tr>
<tr><td>Google Play (in-app review, updates)</td><td>When Play shows a rating prompt</td><td>Handled by Google Play.</td></tr>
<tr><td>Android speech recognition (optional)</td><td>Only when you switch on Voice mode</td><td>Audio is processed by the speech service of your device to recognise "start" and "stop". The app does not record or store audio.</td></tr>
</table>

<h2>5. Permissions and why they are needed</h2>
<ul>
  <li><strong>Internet and network state:</strong> to connect to your proxy and to the services above.</li>
  <li><strong>VPN:</strong> to route traffic through your proxy (section 3).</li>
  <li><strong>Notifications (optional):</strong> to show the connection notification with a Disconnect button and live speed. The setting is off until you allow it.</li>
  <li><strong>Display over other apps (optional):</strong> to show a small floating button with the connection status, time and country, and to switch the proxy on or off. It is off by default. The button does not read your screen, other apps or any content, and it collects no data. You can turn it off in Settings or drag it to the X to hide it.</li>
  <li><strong>Foreground service:</strong> keeps the connection and the optional floating button running while they are in use.</li>
  <li><strong>Microphone (optional):</strong> only for Voice mode.</li>
  <li><strong>Advertising ID:</strong> used by ads.</li>
  <li><strong>List of installed apps:</strong> the Routing and Firewall screens show your launchable apps so you can choose which ones use the proxy. The list stays on your device.</li>
</ul>

<h2>6. Built-in tools</h2>
<p>The 2FA code generator, password generator and name generator work entirely on your device. A 2FA secret key you paste is used to calculate the code and is not saved or sent anywhere. Generated passwords and names are not stored or sent. Generated names are for testing and privacy; do not use them to impersonate or deceive anyone.</p>

<h2>7. Retention and deletion</h2>
<p>We do not hold your data on our servers. Data on your device stays until you delete it: clear the log or usage history inside the app, clear the app's storage in Android settings, or uninstall the app. Data held by third parties (for example ads or Google Sign-In) is governed by their policies.</p>

<h2>8. Security</h2>
<p>Profiles and settings are kept in the app's private storage on your device, which other apps cannot normally read. No method of storage is perfectly secure, and a rooted or compromised device may expose app data. Use a proxy account that you can change if needed.</p>

<h2>9. Children</h2>
<p>The app is not directed to children under 13 and we do not knowingly collect data from them.</p>

<h2>10. Your choices and rights</h2>
<p>You can use the app without an account, turn off optional features, change ad consent in Settings, and delete data as described above. Depending on where you live (for example the EU/EEA, UK or California) you may have rights to access, correct or delete personal data held about you. Because we do not hold your data, most of it is already under your control; contact us if you have a request.</p>

<h2>11. Changes</h2>
<p>We may update this policy when the app changes. The date at the top shows the latest version. Significant changes will also be described in the app's release notes.</p>

<h2>12. Contact</h2>
<p>[DEVELOPER NAME]<br>Email: [YOUR EMAIL ADDRESS]</p>
</body>
</html>
