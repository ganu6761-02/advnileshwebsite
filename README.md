# Advocate Nilesh Bangar — website

A responsive, static website built with HTML, CSS, and JavaScript. No build step or framework is required.

## Before publishing

Review these details in `index.html` before publishing:

- The call and WhatsApp links are set to `+91 97022 86711`. If the number changes, update the displayed number, the `tel:` link, and the digits-only number in the `https://wa.me/` link (include the country code).
- Replace `hello@example.com` with the real email address.
- Add Nilesh's portrait by replacing the `.portrait-placeholder` block in `index.html` with:

  ```html
  <img class="portrait-image" src="nilesh-bangar.jpg" alt="Adv. Nilesh Bangar">
  ```

  Save the photo as `nilesh-bangar.jpg` in the same folder as `index.html`. Use a professional portrait; the image is styled for a vertical 4:5 crop.
- Confirm the Mumbai location, High Court and Sessions Court practice, and the 10,000+ matters / 1,000+ clients figures with the advocate before publishing.
- Add any qualifications or further biography only if verified. Do not publish unconfirmed claims.
- Confirm the professional title, biography, and disclaimer before publishing.

## Preview locally

Open `index.html` in a browser. For a local HTTP preview, run this from the project folder:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Preview on a phone over Wi-Fi

1. Install the **Live Server** extension in Visual Studio Code and open this website folder.
2. In VS Code Settings (`Ctrl+,`), search for `liveServer.settings.host` and set it to `0.0.0.0`.
3. Click **Go Live**. If Windows Firewall asks, allow access on your private network.
4. On the computer, run `ipconfig` and find the IPv4 address for its Wi-Fi adapter (for example, `192.168.1.8`).
5. Send this link to the phone: `http://192.168.1.8:5500`, replacing the example IP with the computer's address. Check the port shown by Live Server if it chose a different one.

The phone and computer must be on the same Wi-Fi network. Keep VS Code and Live Server running while he checks the page. This is a temporary local preview, not a public website; `localhost` or a `file:` link will not work on his phone. For someone on another network, deploy the site to a hosting provider and share its preview URL instead.

## Update and manage the website

1. Open the website folder in Visual Studio Code.
2. Edit `index.html` to update the name, profile text, practice areas, contact details, or disclaimer. Use Find (`Ctrl+F`) to locate the text you want to change. If you add or rename a section, update its matching link in the header navigation too.
3. To add or change the portrait, put the photo beside `index.html` and follow the portrait instructions above.
4. Save your changes and open `index.html` in a browser to preview them. Check the layout at a mobile width too.
5. Publish the updated site by uploading the website folder to your hosting provider again. If you connect the host to a Git repository instead, publish changes by pushing them to that repository.

`styles.css` controls the design and responsive layout. `script.js` controls the mobile navigation and automatically updated copyright year; most text updates do not require changing either file.

There is no content-management dashboard, database, or contact form. The site does not collect or store messages: visitors contact the advocate directly through their phone, WhatsApp, or email app. Changing website text requires editing the files and publishing the updated site.

## Publish and connect a `.com` domain

1. Register an available `.com` domain through a domain registrar. The domain name and annual renewal price depend on the registrar.
2. Choose static hosting. For the simplest setup, use a provider such as Netlify, Cloudflare Pages, or GitHub Pages and publish this folder (there is no build command; the publish directory is the project root).
3. Add the domain in the hosting provider's dashboard. The provider will show the DNS records to configure.
4. At the registrar, add the exact DNS records supplied by the host. DNS changes can take time to propagate.
5. Enable HTTPS in the hosting dashboard and verify the site at both the apex domain (for example, `example.com`) and `www` if you configure both.
6. Test the phone and WhatsApp links on a mobile device, and test the email link after replacing its placeholder.

Do not publish the site with the placeholder email address. This site has no contact form or server; its contact buttons open the visitor's phone, WhatsApp, or email app.
