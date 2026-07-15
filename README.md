# Whiteboard

This is a lightweight NodeJS collaborative Whiteboard/Sketchboard which can easily be customized...

## Demo

**Demo Whiteboard:** HERE (Reset every night)

---

# Some Features

- Shows remote user cursors while drawing
- Undo / Redo function for each user
- Drag+Drop / Copy+Paste Images or PDFs from PC and Browsers
- Resize, Move, Rotate & Draw Images to Canvas or Background
- Write text and sticky notes
- Save Whiteboard to Image and JSON
- Draw angle lines by pressing **Shift** while drawing (with line tool)
- Draw square by pressing **Shift** while drawing (with rectangle tool)
- Indicator that shows the smallest screen participating
- Keybindings for ALL the functions
- REST API
- Working on PC, Tablet & Mobile

---

# Projects using this Whiteboard

- Meetzi - WebRTC Conference Tool
- LAMS - Managing and delivering online Collaboration learning activities
- Accelerator - WebRTC Conference Tool
- Your Project Here...

---

# Install the App

You can run this app with and without Docker.

## Without Docker

1. Install the latest Node.js (version >= 12)
2. Clone the app
3. Run

```bash
npm install
```

4. Start the server

```bash
npm run start:prod
```

5. Visit

```
http://YOURIP:8080
```

## With Docker

```bash
docker run -d -p 8080:8080 rofl256/whiteboard
```

Visit

```
http://YOURIP:8080
```

---

# Development

Run

```bash
npm run start:dev
```

Backend and frontend development servers will start automatically.

Visit

```
http://localhost:8080
```

---

# Default Keyboard Shortcuts

| Result | Windows/Linux | macOS |
|---------|---------------|--------|
| Clear whiteboard | Ctrl + Shift + Del | Cmd + Shift + Del |
| Undo | Ctrl + Z | Cmd + Z |
| Redo | Ctrl + Y | Cmd + Y |
| Select Area | Ctrl + X | Cmd + X |
| Mouse Tool | Ctrl + M | Cmd + M |
| Pen Tool | Ctrl + P | Cmd + P |
| Pan Tool | Ctrl + Space | Cmd + Space |
| Line Tool | Ctrl + L | Cmd + L |
| Rectangle Tool | Ctrl + R | Cmd + R |
| Circle Tool | Ctrl + C | Cmd + C |
| Toggle Shapes | Ctrl + Shift + F | Cmd + Shift + F |
| Toggle Pen/Eraser | Ctrl + Shift + X | Cmd + Shift + X |
| Toggle Main Colors | Ctrl + Shift + R | Cmd + Shift + R |
| Text Tool | Ctrl + A | Cmd + A |
| Eraser | Ctrl + E | Cmd + E |
| Increase Thickness | Ctrl + ↑ | Cmd + ↑ |
| Decrease Thickness | Ctrl + ↓ | Cmd + ↓ |
| Color Picker | Ctrl + Shift + C | Cmd + Shift + C |
| Black | Ctrl + Shift + 1 | Cmd + Shift + 1 |
| Blue | Ctrl + Shift + 2 | Cmd + Shift + 2 |
| Green | Ctrl + Shift + 3 | Cmd + Shift + 3 |
| Yellow | Ctrl + Shift + 4 | Cmd + Shift + 4 |
| Red | Ctrl + Shift + 5 | Cmd + Shift + 5 |
| Save Image | Ctrl + S | Cmd + S |
| Save JSON | Ctrl + Shift + K | Cmd + Shift + K |
| Save to WebDAV | Ctrl + Shift + I | Cmd + Shift + I |
| Load JSON | Ctrl + Shift + J | Cmd + Shift + J |
| Share Whiteboard | Ctrl + Shift + S | Cmd + Shift + S |
| Hide Toolbar | Tab | Tab |
| Move Up | ↑ | ↑ |
| Move Down | ↓ | ↓ |
| Move Left | ← | ← |
| Move Right | → | → |
| Drop Object | Ctrl + Enter | Cmd + Enter |
| Background Image | Shift + Enter | Shift + Enter |
| Cancel | Esc | Esc |
| Delete Object | Delete | Delete |
| Line Tool While Pen Active | Hold Shift | Hold Shift |

---

# URL Parameters

```
http://YOURIP:8080?whiteboardid=MYID&username=MYNAME
```

Available parameters:

- **whiteboardid** → Shared board ID
- **username** → Display name
- **title** → Browser tab title
- **randomid** → Generate random board ID
- **copyfromwid** → Copy an existing whiteboard

---

# Configuration

Create

```
config.run.yml
```

based on

```
config.default.yml
```

Run with custom configuration:

### Local

```bash
node scripts/server.js --config=./config.run.yml
```

### Docker

```bash
docker run -d -p 8080:8080 \
-v $(pwd)/config.run.yml:/config.run.yml:ro \
rofl256/whiteboard \
--config=/config.run.yml
```

---

# Highlights

## Security - Access Token

Start the server with an access token.

Client example:

```
http://YOURIP:8080?accesstoken=mySecToken&whiteboardid=MYID&username=MYNAME
```

---

## REST API

Open

```
http://YOURIP:8080/apidoc/index.html
```

---

## WebDAV Support

Enable

```
enableWebdav: true
```

Open

```
http://YOURIP:8080?webdav=true&whiteboardid=MYID&username=MYNAME
```

Save directly to Nextcloud/WebDAV.

---

# Things You Should Know

- Whiteboards disappear after restart unless file database is enabled.
- Layout can be customized without editing `whiteboard.js`.
- Export boards as Image or JSON.

---

# Nginx Reverse Proxy

```nginx
location /whiteboard/ {
    proxy_set_header HOST $host;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection upgrade;
    proxy_pass http://YOURIP:8080/;
}
```

---

# Apache Reverse Proxy

```apache
<VirtualHost example.org:443>

ProxyPass "/whiteboard/" "http://YOURIP:8080/"
ProxyPassReverse "/whiteboard/" "http://YOURIP:8080/"

</VirtualHost>
```

---

# Nextcloud Integration

1. Install the app.
2. Enable **External Sites**.
3. Add

```
https://YOURIP/whiteboard/?whiteboardid=WHITEBOARDNAME&username={uid}
```

(Optional)

Upload the icons from

```
doc/nextcloud_icons/
```

to the External Sites section and use them as the app icon.
