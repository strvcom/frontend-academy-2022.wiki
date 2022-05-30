> Speaker: [Daniel Kraus](https://www.linkedin.com/in/daniel-kraus/)

## Resources

- [Pull Request](https://github.com/strvcom/frontend-academy-2022/pull/4)
- [Recording](https://drive.google.com/file/d/1C0MDj0wRb0Xsrh8eQMQh_5AybVygfj2L/view?usp=sharing) (Gdrive)
- [Slides](https://docs.google.com/presentation/d/1WjPdaHxQN2LrvCJAoapPhyG66tGvGUekd1Z1J_7TBsI/edit?usp=sharing) (Google Slides)
- [Slides](https://drive.google.com/file/d/1E8i5XSulWo56dFGOoV9hzlyZjzVmonOk/view?usp=sharing) (PDF)

#### Other resources

- [A11Y Project Checklist](https://www.a11yproject.com/checklist/)
- [“Accessible headings structure”](https://www.a11yproject.com/posts/how-to-accessible-heading-structure) on A11Y Project
- [MDN Web Docs - HTML](https://developer.mozilla.org/en-US/docs/Learn/HTML)
- [MDN Web Docs - Accessibility](https://developer.mozilla.org/en-US/docs/Learn/Accessibility)
- Something more advanced to study later on, [Structured Data and its impact on SEO](https://developers.google.com/search/docs/advanced/structured-data/intro-structured-data)

***


**Main message**: HTML may seem boring and legacy at first sight, but in fact it is a crucial core of any website. HTML is so rich and its proper usage brings you a lot of functionality for free. Plus it is arguably easier for everyone (humans & robots:)) to understand the structure of your app/content.

**Main goal:** Not to teach all elements & aspects of HTML, but to set up the mindset that HTML is important, powerful and can make your life much easier. Keep exploring it!

## Prerequisites
- [Firefox](https://www.mozilla.org/en-US/firefox/new/) for its [Accessibility Inspector](https://firefox-source-docs.mozilla.org/devtools-user/accessibility_inspector/index.html#Accessing_the_Accessibility_Inspector)
- [Chrome Vox](https://chrome.google.com/webstore/detail/screen-reader/kgejglhpjiefppelpmljglcjbhoiplfn) - Screen Reader extension for Chrome

## 1. Divs vs. Semantic (HTML5,...)
- `<div role="complementary">` vs. `<aside>`, or `<div role="navigation">` vs. `<nav>`, find more about Roles in [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/Accessibility/WAI-ARIA_basics#enter_wai-aria).
-  Check semantic implication (understanding the structure of content, screenreaders) as well as accessibility tree

## 2. Event List / Dashboard
- Should be unsorted list  
- Navigation
   - Must be buttons, there's a difference between onClick handlers on plain `li` vs. `buttons`
       - `<li role="button" tabIndex="0" onClick={onChange}>` = `<button onClick={onChange}>` [Non-semantic buttons vs. semantic buttons](https://developer.mozilla.org/en-US/docs/Learn/Accessibility/WAI-ARIA_basics#describing_non-semantic_buttons_as_buttons)
   - You should use `aria-label` when a button has only an SVG as a child, not text (Applies to CreateButton too). [aria-label on MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-label#description)

## 3. Headings Order
 - Never ever use it based on font size, but based on context
 - Should not be skipped H1 -> H3 [Accessibility concerns](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements#accessibility_concerns)
 - One H1 per page (HTML5 introduced a way for multiple H1 per page when divided by sections, [but it was never adopted](https://stevefaulkner.github.io/Articles/The%20HTML5%20Document%20Outline.html)). Read this excellent article about Headings on [A11Project](https://www.a11yproject.com/posts/how-to-accessible-heading-structure/).
 - On Login, Create Event is clearly H1, not the "Great Kid. Don't get cocky."
 - In case of the Dashboard (given the design), there's practically missing H1 (Dashboard) -> H2 (Events) -> to eventually have H3 ([name of event]). We can trick this – The H1 and H2 will be hidden later via CSS and absolute position and text-indent (ideally).
    - Check semantic implication as well as accessibility tree

## 4. Forms
- Inputs must be wrapped in `<form>` to ensure the form is submittable by ENTER key out of box.
   - Submit button should be within the `form`, if not, you can use `form="yo-form"` on the submit button outside the `<form id="yo-form">`. [Explanation of form attribute on MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button#attr-form)
- Button element [has default](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button#attr-type) `type="submit"`. There's a difference between `type="submit"` and `type="button"`. If there is a button (Password Visibility Toggle in our case) within the form that is not supposed to submit it, always define `type="button"`.
- Input `type` is important because of:
    - It has impact on appropriate keyboard on mobile
    - It brings by default appropriate format validation (in case of email)
    - `name` has impact on autocomplete (firstname, lastname, etc.)
![input-type-keyboard](https://user-images.githubusercontent.com/5732213/169483622-c24f6410-77d9-4858-b915-65bfab656ba3.png)

## 5. Head Element
- Use `next/head`, see more about that in [the Next.js docs](https://nextjs.org/docs/api-reference/next/head)
- Use [realfavicongenerator.net](https://realfavicongenerator.net)
- `og:image` should have 1200x630px, PNG works the best as Facebook uses aggressive compression
   - Debugging tools:
       - [Facebook](https://developers.facebook.com/tools/debug/sharing/) 
       - [Twitter](https://cards-dev.twitter.com/validator)
       - [Linkedin](https://www.linkedin.com/post-inspector/inspect/)

## 6. Common Mistakes
- `<button>` nested within `<a>` is invalid HTML. See this [Stackoverflow discussion](https://stackoverflow.com/questions/6393827/can-i-nest-a-button-element-inside-an-a-using-html5).
- `<i>` used for icons is a bad practice from Bootstrap. Don't do it. Find the right meaning in the [Web MDN docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/i).
- Missing `alt` attribute on `<img>` completely is not valid HTML. There's a difference between blank `alt=""` and none. Checkout this explanation on [WebAIM](https://webaim.org/techniques/alttext/).
