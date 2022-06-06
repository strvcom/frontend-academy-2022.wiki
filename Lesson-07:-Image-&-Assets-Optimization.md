> Speaker: [Dave Nguyen](https://www.linkedin.com/in/iamhai/)

## Resources

* [Pull Request](https://github.com/strvcom/frontend-academy-2022/pull/6)
* [Recording](https://drive.google.com/file/d/1xcJnVthuG3eaIxlmxCtkgkG2SJ-lRcCc/view?usp=sharing) (Gdrive)
* [Slides](https://docs.google.com/presentation/d/1LgVE7-FUz170ji2QRdzg5s_oNhvc7VUVMRFVuAqAHng/edit?usp=sharing) (Google Slides)
* [Slides](https://drive.google.com/file/d/1WU8RyqGpfApJ5l3HdVSiHsUwqtCPadAQ/view?usp=sharing) (PDF)

---

## 1. Images

<details>
  <summary>Current Image Formats</summary>
  <br/>

  *  JPEG
     * Ideal for photographic content
     * Significantly smaller than PNGs
  *  PNG
     * Ideal for graphics that have sharp contrast
     * Supports transparency
  *  GIF
     * Predecessor to PNG
     * Known for animation
  *  WEBP
     * ~30% smaller than JPEG
     * 26% smaller than PNG
     * Supports transparency
     * [Partially supported](https://caniuse.com/?search=webp) on all major browsers
     * Preferred option to use in 2022 with JPEG/PNG fallback
  *  SVG
     * Vector based format
     * Best for icons
</details>

<details>
  <summary>New Image Formats</summary>
  <br/>
  
  *  AVIF
     * Open-source image format
     * High quality compressed (50% size of JPEG and 20% size of WEBP)
     * Supported on Chrome, Firefox and Opera
     * High quality compressed (50% size of JPEG and 20% size of WEBP)
     * Preferred option to use in 2022 with WEBP/JPEG/PNG fallback
  *  JPEG XL
     * Designed to outperform existing raster formats and become their replacement
     * Supported only on Safari
  *  HEIF and HEIC
     * HEIF = can store individual images and image sequences
     * HEIC = can store both image and video files (Live Photos)
</details>

<details>
  <summary>Image Optimization</summary>
  <br/>

  Process of delivering high-quality images in the right format, dimension, size, and resolution while keeping the smallest possible size.
  
  *  Improves page load speed _(which is directly related to SEO ranking)_
  *  Boosts websites’ SEO ranking _(thanks to page load speed)_
  *  Improves UX
</details>

<details>
  <summary>Lossy vs Lossless Compression</summary>
  <br/>
  
  *  Lossy Compression
     * Reduces file sizes by removing as much data as possible
     * Reduces image quality
     * JPEG
  *  Lossless compression
     * Strips metadata and non-essential information that doesn’t impact the picture’s appearance or quality
     * PNG, GIF
  *  What about WEBP and AVIF?
     * They support both lossy and lossless compression
</details>

<details>
  <summary>Tools For Image Optimization</summary>
  <br/>

  * [Squoosh](https://squoosh.app/)
     * Compress and convert to new image formats
  * [ImageOptim](https://imageoptim.com/)
     * Lossless compression
</details>

<details>
  <summary>Code Snippets</summary>
  <br/>

  * `<img />` with `width` and `height`
    * Use both width and height to set the intrinsic size of the image, allowing it to take up space before it loads, to mitigate content layout shifts.
      ```html
        <img src="puppy.jpg" alt="Cute puppy" width="700" height="400" />
      ```
  * `<img />` with `srcset` and `sizes`
    * Using responsive images is the practice of serving multiple versions of the same image so the browser can choose the version that works best for the user’s device.
      ```html
       <img
         src="puppy-800w.jpeg"
         alt="Cute puppy"
         srcset="puppy-400w.jpeg 400w, puppy-800w.jpeg 800w"
         sizes="(max-width: 900px) 400px,
                800px"
       />
      ```
  * `<img />` with `srcset` by pixel density
    * Allows the browser to choose an appropriate resolution image based on display resolutions.
      ```html
       <img
         src="puppy@1x.jpeg"
         alt="Cute puppy"
         width="32"
         height="32"
         srcset="puppy@1x.jpeg 1x, 
                 puppy@2x.jpeg 2x"
       />
      ```
   * `<img />` with native lazy loading
    * Tell browser to defer loading of images that are off-screen until the user scrolls near them.
      ```html
       <img
         src="puppy@1x.jpeg"
         alt="Cute puppy"
         width="32"
         height="32"
         srcset="puppy@1x.jpeg 1x, 
                 puppy@2x.jpeg 2x"
         loading="lazy"
       />
      ```
  * `<picture />` for multiple sources
    * The browser can choose which image format to display using the `<picture>` element. The `<picture>` element supports multiple `<source> `elements, which can reference sources for formats like webp.
      ```html
      <picture>
         <source srcset="puppy.webp" type="image/webp">
         <source srcset="puppy.jpg" type="image/jpeg">
         <!-- fallback -->
         <img src="puppy.jpg" alt="Cute puppy">
      </picture>
      ```
</details>

<details>
  <summary>Next Image</summary>
  <br/>
  Next.JS comes up with the out of box solution which will do all the magic for you.
  <br/>
  <br/>

   * Local Images
     * The `import` must be static so it can be analyzed at build time.
   * External Images
     * You have to [add `domains`](https://nextjs.org/docs/basic-features/image-optimization#domains) to the `next.config.js`  
      ```js
        import Image from 'next/image'

        import puppyImage from './assets/puppy.jpeg'

        export const Component = () => (
            <Image
              src={puppyImage}
              alt="A cute puppy"
              width={400}
              height={800}
           />
      ```
</details>


<details>
  <summary>Resources</summary>
  <br/>

  * [Web Almanac 2021 report by HTTP Archive - Images](https://almanac.httparchive.org/en/2021/media#images)
  * [Image Optimization by Addy Osmani](https://www.smashingmagazine.com/printed-books/image-optimization/)
  * [Best Image Formats for Websites Compared―PNG, JPG, GIF, and WebP](https://wpmudev.com/blog/best-image-formats-png-vs-jpg-svg-gif-webp/)
  * [WEBP, AVIF, and JPEG XL, Better Image Formats For Websites](https://medium.com/codex/webp-avif-and-jpeg-xl-better-image-formats-for-websites-31df8e48c507)
  * [Using Modern Image Formats: AVIF And WebP](https://www.smashingmagazine.com/2021/09/modern-image-formats-avif-webp/)
  * [What is HEIC and HEIF](https://heic.imobie.com/heif-and-heic.htm)
  * [What Is the Difference in Lossy vs Lossless Compression?](https://www.elegantthemes.com/blog/wordpress/lossy-vs-lossless-compression)
  * [MDN - Responsive Images](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
  * [MDN - Lazy Loading](https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading)
  * [Next Image](https://nextjs.org/docs/api-reference/next/image)
  * [Next Image Optimization](https://nextjs.org/docs/basic-features/image-optimization)
</details>

## 2. SVGs

<details>
  <summary>Best Practices</summary>
  <br/>

  *  Icons as SVGs
  *  Icons as standalone React components
     * Reusable
     * Passing props
  *  Icons are placed along its using component. It's a good practice and it helps maintenance of the project
</details>

<details>
  <summary>SVG Optimization</summary>
  <br/>

  *  Stripping out anything that is unnecessary
  *  [SVGOMG](https://jakearchibald.github.io/svgomg/)
     * Best tool for SVG Optimization
</details>

<details>
  <summary>Code Snippets</summary>
  <br/>

  * Use `currentColor` to be able to style it
     ```js
        import type { FC } from 'react'

        export const LogoIcon: FC = (props) => {
          return (
            <svg
              width="29"
              height="28"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
              {...props}
            >
              <path
                fillRule="evenodd"
                clipRule="evenodd"
                d="M.078 27V.058H16.95v4.94H5.322v6.156h10.526v4.674H5.322v6.232H16.95V27H.078Zm21.47-3.192c0-.963.336-1.78 1.007- 
                   2.451.671-.671 1.488-1.007 2.451-1.007.481 0 .937.089 1.368.266a3.393 3.393 0 0 1 1.862 1.843c.177.418.266.868.266 
                   1.349A3.419 3.419 0 0 1 26.374 27c-.43.177-.887.266-1.368.266-.963 0-1.78-.336-2.451-1.007-.671-.671-1.007-1.488-1.007- 
                   2.451Z"
                fill="currentColor"
              />
            </svg>
          )
         }  
      ```
</details>

## 3. Fonts

<details>
  <summary>Fonts Formats</summary>
  <br/>

  *  TTF (TrueType Font)
  *  OTF (OpenType)
  *  EOT (Embedded Open Type)
  *  WOFF/WOFF2 (Web Open Font Format)
     * OTF or TTF with metadata and compression
     * Supported by all major browsers
     * Recommended
</details>

<details>
  <summary>Fonts Optimization</summary>
  <br/>

  *  Font Rendering
     * `font-display` informs the browser how it should proceed with text rendering when the web font has not loaded.
     * If performance is a top priority: Use `font-display: optional`. This is the most "performant" approach: text render is delayed for no longer than 100ms and there is assurance that there will be no font-swap related layout shifts.
     * If displaying text in a web font is a top priority: Use `font-display: swap` but make sure to deliver the font early enough that it does not cause a layout shift.

 *  Font Usage
     * Use WOFF/WOFF2 format
     * Use system fonts instead

 *  Next.JS
     * Since version 10.2, Next.js has built-in web font optimization
     * Currently supports only Google Fonts and Typekit

 *  Should I use self-hosted fonts?
     * On paper, using a self-hosted font should deliver better performance as it eliminates a third-party connection setup
     * If you are considering using self-hosted fonts, confirm that your site is using a Content Delivery Network (CDN) and HTTP/2 protocols. Without use of these technologies, it is much less likely that self-hosted fonts will deliver better performance.
</details>

<details>
  <summary>Code Snippets</summary>
  <br/>

  * Custom fonts with `font-face`
     ```css
       @font-face {
         font-family: "Open Sans";
         src: url("/fonts/OpenSans-Regular-webfont.woff2") format("woff2"),
              url("/fonts/OpenSans-Regular-webfont.woff") format("woff");
         font-display: swap;
         font-style: normal;
         font-weight: 400;
       }
      ```
  * Google Fonts with `<link>`
     ```html
        <head>
          <link rel="preconnect" href="https://fonts.googleapis.com" />
          <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
          <link
            href="https://fonts.googleapis.com/css2?family=Hind:wght@400;500&family=Playfair+Display&display=swap"
            rel="stylesheet"
          />
       </head>
      ```
  * `font-smoothing`
    *  Smooth the font on the level of the pixel, as opposed to the subpixel. Switching from subpixel rendering to antialiasing for light text on dark backgrounds makes it look lighter.
    * Works only on macOS
     ```css
       body, html {
          font-family: 'Open Sans', sans-serif;
          -moz-osx-font-smoothing: grayscale;
          -webkit-font-smoothing: antialiased;
       }
      ```
</details>

<details>
  <summary>Resources</summary>
  <br/>

  * [Web Almanac 2020 report by HTTP Archive - Fonts](https://almanac.httparchive.org/en/2020/fonts)
  * [MDN - Font Face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face)
  * [MDN - Font Display](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display)
  * [MDN - Font Smoothing](https://developer.mozilla.org/en-US/docs/Web/CSS/font-smooth)
  * [Next.JS - Font Optimization](https://nextjs.org/docs/basic-features/font-optimization)
  * [Optimizing Google Fonts Performance](https://www.smashingmagazine.com/2019/06/optimizing-google-fonts-performance/)
  * [How to optimise fonts for a faster website](https://getpublii.com/blog/how-to-optimise-fonts-for-a-faster-website.html)
  * [Best practices for fonts](https://web.dev/font-best-practices/)
</details>