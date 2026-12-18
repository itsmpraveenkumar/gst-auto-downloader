# gstdownloader
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GST Returns Auto Downloader - Privacy Policy</title>
<style>
  body { margin: 0; background: #ffffff; color: #1f2937; font: 16px/1.65 "Segoe UI", system-ui, -apple-system, sans-serif; }
  main { max-width: 720px; margin: 0 auto; padding: 40px 16px 64px; }
  h1 { font-size: 28px; line-height: 1.25; margin: 0 0 4px; }
  h2 { font-size: 19px; margin: 32px 0 8px; }
  .updated { color: #6b7280; margin: 0 0 24px; }
  ul { padding-left: 22px; }
  li { margin: 4px 0; }
  code { background: #f3f4f6; padding: 1px 5px; border-radius: 4px; font-size: 14px; }
  @media (prefers-color-scheme: dark) {
    body { background: #111827; color: #e5e7eb; }
    .updated { color: #9ca3af; }
    code { background: #1f2937; }
  }
</style>
</head>
<body>
<main>
  <h1>Privacy Policy: GST Returns Auto Downloader</h1>
  <p class="updated">Last updated: 18 December 2026</p>

  <p>GST Returns Auto Downloader is a Chrome extension that downloads your own GST returns from the official GST portal (<code>gst.gov.in</code>) to your computer. This policy explains what data the extension handles and what it does with it.</p>

  <h2>Summary</h2>
  <p>Everything the extension does happens inside your own browser. It has no server, collects no analytics and sends your data to nobody. It talks only to the GST portal, using the session you opened when you logged in.</p>

  <h2>Data the extension handles</h2>
  <ul>
    <li><strong>Your GSTIN and business name</strong>, read from the GST portal after you log in. These are shown in the extension's panel and used to name your files and folders.</li>
    <li><strong>Your GST return data</strong> (GSTR-1, 1A, 2A, 2B, 3B and Overall Summary), fetched from the GST portal only when you start a download, or through the Auto ZIP option, which you can switch off. The data is saved straight into your Downloads folder as JSON, PDF or ZIP files.</li>
  </ul>
  <p>The extension never reads, stores or sends your GST portal username or password.</p>

  <h2>Data stored in your browser</h2>
  <ul>
    <li><strong>Settings</strong>, kept until you remove the extension: panel position, ticked returns, selected financial year, and the Keep alive and Auto ZIP switches.</li>
    <li><strong>Session data</strong>, deleted when you close the browser: the progress of a download in progress, when Auto ZIP last ran for each GSTIN and year, and your GSTIN and business name. Next to these, the extension keeps a one-way fingerprint (SHA-256 hash) of your login, so this information is never reused after a different user logs in. The fingerprint cannot be turned back into your login details.</li>
  </ul>
  <p>This data is stored with Chrome's own extension storage on your computer. It is not synced or uploaded anywhere.</p>

  <h2>Network requests</h2>
  <p>The extension sends requests only to the GST portal (<code>*.gst.gov.in</code>). It does not contact any other server, and it does not load code from the internet.</p>
  <p>If the <em>Keep alive</em> switch is on (the default), the extension checks in with the GST portal every 4 minutes while a portal tab is open, so your session does not time out in the middle of a long download. You can switch it off in the panel at any time. We recommend switching it off on shared computers.</p>

  <h2>Sharing and sale of data</h2>
  <p>Your data is not sold, shared or transferred to anyone. It is not used for advertising, for credit or lending decisions, or for any purpose other than downloading your GST returns.</p>

  <h2>Your files</h2>
  <p>Downloaded files are saved in <code>Downloads/GST/&lt;GSTIN&gt;/FY&lt;year&gt;/</code> on your computer. You control them, and you can move or delete them like any other file.</p>

  <h2>Removing your data</h2>
  <p>To remove everything the extension stores, uninstall it from <code>chrome://extensions</code>. Session data is also deleted each time you close the browser. Downloaded files stay in your Downloads folder until you delete them.</p>

  <h2>Changes to this policy</h2>
  <p>If the extension's handling of data changes, this page will be updated and the date above changed.</p>

  <h2>Contact</h2>
  <p>Questions about this policy: <a href="mailto:itsmpraveenkumar@gmail.ccom">itsmpraveenkumar@gmail.ccom</a></p>

  <p><em>This extension is an independent tool. It is not made by, or affiliated with, the Goods and Services Tax Network (GSTN) or the Government of India.</em></p>
</main>
</body>
</html>
