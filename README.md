# Online Bookshelf (SAM3 → Contours → Interactive SVG)

Hover a bookshelf photo and highlight each book using **pixel-accurate SVG paths**.

### Demo (clone-and-run)

```bash
git clone https://github.com/ramirolc02/online-bookshelf.git
cd online-bookshelf
python3 -m http.server 8000
```

Open:

- `http://localhost:8000/demo.html`

What you should see:

- A single image (`images/books.jpg`)
- An SVG overlay whose `<path>` elements highlight on hover using the contours from `book_masks.json`

### How it works

This repo’s core idea is: **SAM3 gives pixel masks → we extract boundaries → we ship compact SVG paths to the browser**.

#### 1) Segment with SAM3 (pixel masks)

- Run SAM3 with a text prompt (e.g. `"book"`).
- The important output is `masks_logits` shaped like `[N, 1, H, W]` (one mask per detected object).
- Convert logits to a binary mask using the decision boundary at 0:
  - `mask = (masks_logits > 0)`

#### 2) Convert masks to contours (OpenCV)

For each binary mask:

- Convert to `uint8` image (`0` / `255`).
- Extract outer boundaries:
  - `cv2.findContours(mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)`
- Pick the largest contour (helps ignore small artifacts).
- Simplify vertices with Douglas–Peucker to keep paths small while preserving shape:
  - `cv2.approxPolyDP(contour, epsilon, True)`

Result: a list of \((x, y)\) vertices per book (typically ~50–80 points).

#### 3) Emit `book_masks.json` (compact web payload)

We serialize:

- **`width` / `height`**: original image dimensions (used for the SVG `viewBox`)
- **`books[].path`**: SVG path string using `M ... L ... Z`
- Optional metadata: `score`, `bbox`, `num_points`

#### 4) Render the overlay in the browser

In `demo.html`:

- The `<img>` is the background.
- An absolutely-positioned `<svg>` sits on top.
- `svg.viewBox = "0 0 <width> <height>"` ensures coordinate alignment at any display size.
- Pointer events pattern:
  - SVG container: `pointer-events: none`
  - Individual paths: `pointer-events: all`
- CSS hover updates `fill`/`stroke` for highlight.
