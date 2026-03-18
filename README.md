# PixelDiet

PixelDiet is a lightweight browser-based image compressor. It runs entirely on the client side, so images stay on the user's device and are never uploaded to a server.
Live link : https://pixeldietimagecompress.netlify.app/

## Features

- Compress images directly in the browser
- Compare original and compressed output with a before/after slider
- Export as `JPEG`, `WebP`, or `PNG`
- No backend, no login, no server upload
- Works as a simple static HTML app

## Run Locally

You can open the file directly in a browser:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080/pixeldiet-compressor.html
```

## Production Notes

The project has been cleaned up for safer static deployment:

- Removed third-party font dependency
- Added a restrictive Content Security Policy
- Added referrer protection
- Replaced inline event handlers with JavaScript listeners
- Switched compression output to `Blob` handling for better memory usage
- Added input limits for very large files and images
- Added clearer loading and error states
- Improved keyboard accessibility for the comparison slider

## Deployment

This project can be deployed to any static hosting platform, including:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- Nginx or Apache

If you deploy it publicly, it is better to set security headers at the server level in addition to the in-document protections.

Recommended headers:

```text
Content-Security-Policy: default-src 'self'; img-src 'self' data: blob:; style-src 'self' 'unsafe-inline'; script-src 'self' 'unsafe-inline'; object-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'; connect-src 'none'; font-src 'self' data:;
Referrer-Policy: no-referrer
X-Content-Type-Options: nosniff
Permissions-Policy: camera=(), microphone=(), geolocation=()
Cross-Origin-Opener-Policy: same-origin
```

## Limitations

- Very large images are intentionally blocked for stability
- PNG export is lossless, so the quality slider is disabled in PNG mode
- Animated formats may not preserve animation after canvas-based export

## License

No license file has been added yet. Add one before publishing or distributing the project.
