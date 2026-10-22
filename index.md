<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NR Proxy – Privacy Policy</title>
<meta name="description" content="Privacy Policy for the NR Proxy Android app.">
<style>
  :root { --bg:#f5f7fb; --card:#ffffff; --text:#162033; --muted:#5b6678; --gold:#9a7412; --line:#e3e8f0; }
  @media (prefers-color-scheme: dark) {
    :root { --bg:#0b1426; --card:#121d35; --text:#e8edf6; --muted:#9aa7bd; --gold:#e8be3c; --line:#233355; }
  }
  * { box-sizing: border-box; }
  body { margin:0; background:var(--bg); color:var(--text); font:16px/1.65 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif; }
  .wrap { max-width:820px; margin:0 auto; padding:24px 16px 56px; }
  header { padding:28px 0 8px; }
  h1 { margin:0 0 4px; font-size:2rem; }
  .brand { color:var(--gold); font-weight:700; letter-spacing:.04em; text-transform:uppercase; font-size:.85rem; }
  .meta { color:var(--muted); font-size:.92rem; }
  section { background:var(--card); border:1px solid var(--line); border-radius:14px; padding:18px 20px; margin:16px 0; }
  h2 { margin:0 0 8px; font-size:1.15rem; color:var(--gold); }
  ul { padding-left:1.2rem; margin:8px 0; }
  li { margin:4px 0; }
  a { color:var(--gold); }
  table { width:100%; border-collapse:collapse; font-size:.95rem; }
  th, td { text-align:left; padding:8px 6px; border-bottom:1px solid var(--line); vertical-align:top; }
  th { color:var(--muted); font-weight:600; }
  footer { color:var(--muted); font-size:.9rem; text-align:center; margin-top:28px; }
</style>
</head>
<body>
<div class="wrap">
  <header>
    <div class="brand">NR Proxy</div>
    <h1>Privacy Policy</h1>
    <div class="meta">Last updated: October 22, 2026 &nbsp;·&nbsp; App package: com.metaproxy.metaproxy</div>
  </header>

  <section>
    <h2>1. Introduction</h2>
    <p>NR Proxy ("the app", "we") is an Android app that routes your device's internet traffic through a proxy server that <strong>you</strong> provide. This policy explains what information the app uses, why, and the choices you have. By using the app you agree to this policy.</p>
  </section>

  <section>
    <h2>2. Information the app uses</h2>
    <ul>
      <li><strong>Proxy details you enter</strong> – server address, port, protocol, and optional username and password. These are saved on your device (credentials in the device's secure storage) and are used only to connect to the proxy you chose.</li>
      <li><strong>Network traffic</strong> – to work, the app uses Android's VPN service (VpnService) and passes your device traffic to the proxy server you configured. The app does not read, sell, or store the content of your traffic on any server of ours. Your proxy provider can see traffic that passes through it, so choose a provider you trust.</li>
      <li><strong>Proxy location lookup</strong> – after you connect, the app asks public IP-information services (currently <em>ipwho.is</em> and <em>ipapi.co</em>) for the location of the IP address you are using. The result (IP address, country, region, city, ZIP code, ISP) is shown on screen and is not stored by us.</li>
      <li><strong>Installed apps list</strong> – if you use Split Tunneling, the app reads the list of installed apps and their icons on your device so you can choose which apps use the proxy. This list stays on your device and is not sent anywhere.</li>
      <li><strong>Microphone (optional Voice Mode)</strong> – if you turn on Voice Mode and allow the microphone permission, the app listens for the spoken words "start" and "stop" while it is open, to turn the proxy on or off. Recognition is performed by the speech-recognition service of your Android device (usually provided by Google). The app does not record or save your voice. You can turn Voice Mode off at any time in Settings.</li>
      <li><strong>Google Sign-In (optional)</strong> – if you choose to sign in with Google, the app receives your name, email address and Google account ID from Google. These are kept on your device to show your signed-in state.</li>
      <li><strong>Connection log and diagnostics</strong> – the Logging screen shows recent connection events and speed on your device. Anonymous crash or diagnostic information may be collected by Google Play services to help improve app stability.</li>
      <li><strong>Settings and preferences</strong> – theme, language, split-tunneling choices and similar settings are saved on your device. If you use the import/export option, the file is created and stored where you choose.</li>
    </ul>
  </section>

  <section>
    <h2>3. How we use information</h2>
    <ul>
      <li>To connect your device to the proxy server you configured and keep the connection working.</li>
      <li>To show the proxy's location and your connection status and speed.</li>
      <li>To provide optional features you turn on (Voice Mode, Split Tunneling, Quick Settings tile, Google Sign-In).</li>
      <li>To keep the app stable and secure.</li>
    </ul>
    <p>We do not sell your personal information and we do not use it for advertising profiles.</p>
  </section>

  <section>
    <h2>4. Third-party services</h2>
    <table>
      <tr><th>Service</th><th>Why it is used</th></tr>
      <tr><td>Google Play services / Google Sign-In</td><td>Optional sign-in, app distribution and diagnostics. See <a href="https://policies.google.com/privacy" rel="noopener">Google's Privacy Policy</a>.</td></tr>
      <tr><td>Android speech recognition</td><td>Understands "start" and "stop" when Voice Mode is on.</td></tr>
      <tr><td>ipwho.is and ipapi.co</td><td>Shows the location of the IP address you are using.</td></tr>
      <tr><td>Google AdMob (only if ads are enabled in a future version)</td><td>Shows ads in the free edition. If ads are turned on, Google may use an advertising ID as described in <a href="https://policies.google.com/technologies/ads" rel="noopener">Google's ad policy</a>. You can reset or disable your advertising ID in Android settings.</td></tr>
    </table>
    <p>Each third party has its own privacy policy and handles data under its own terms.</p>
  </section>

  <section>
    <h2>5. Data storage, retention and deletion</h2>
    <p>Your proxy profiles, settings and sign-in details are stored on your device. We do not operate servers that receive your proxy credentials or traffic. You can delete this data at any time by removing profiles inside the app, signing out, clearing the app's storage in Android settings, or uninstalling the app. Because we do not hold your data on our servers, there is nothing further for us to delete on your behalf.</p>
  </section>

  <section>
    <h2>6. Security</h2>
    <p>Proxy credentials are stored using the device's secure storage. No method of storage or transmission is completely secure, and we cannot guarantee absolute security. Whether your traffic is encrypted depends on the proxy protocol and the websites or apps you use.</p>
  </section>

  <section>
    <h2>7. Permissions the app requests</h2>
    <ul>
      <li><strong>Internet / Network state</strong> – to connect through the proxy and detect connection changes.</li>
      <li><strong>VPN service</strong> – to route device traffic to your proxy (Android asks for your confirmation).</li>
      <li><strong>Foreground service and notifications</strong> – to keep the connection running and show its status.</li>
      <li><strong>Microphone</strong> – only for optional Voice Mode.</li>
      <li><strong>Advertising ID</strong> – only used if ads are enabled.</li>
    </ul>
  </section>

  <section>
    <h2>8. Acceptable use</h2>
    <p>You are responsible for the proxy servers you use and for following the laws of your country and the terms of the services you access. The app does not provide proxy servers.</p>
  </section>

  <section>
    <h2>9. Children's privacy</h2>
    <p>NR Proxy is not directed to children under 13, and we do not knowingly collect personal information from children.</p>
  </section>

  <section>
    <h2>10. Changes to this policy</h2>
    <p>We may update this policy from time to time. The "Last updated" date at the top shows the latest version. Continued use of the app after a change means you accept the updated policy.</p>
  </section>

  <section>
    <h2>11. Contact us</h2>
    <p>Questions about this policy? Email: <a href="mailto:mdraselphd2@gmail.com">YOUR_EMAIL_HERE</a><br>
    Community: <a href="https://t.me/nr_proxy_app" rel="noopener">t.me/nr_proxy_app</a></p>
  </section>

  <footer>© 2026 NR Proxy</footer>
</div>
</body>
</html>
