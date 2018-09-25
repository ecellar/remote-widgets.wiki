WORK IN PROGRESS

h2. Overview

The eCellar Remote Widgets system uses a combination of [[HTML Templates]] and JSON-based [[Content]] definitions to render the English version of all wording seen by your site visitor.

You may:

- Customize any of the wording
- Create your own content definitions
- Create translations for other languages

Let's go over some of the basics...

h2. Content Placeholders

Our HTML templates include curly-braced placeholders that are replaced at runtime by the SPA. A placeholder may be replaced by data from the winery database or by messages from our content files.

For our discussion here, we are interested in placeholders that are replaced by messages.

Here's an example:

bc. {message:ProductDetail/AddToCartButton}

In that example, the part after the colon tells the SPA what message to display.


