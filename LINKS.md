# lifedose website: link guide for developers

## 1. Add the three Amazon URLs

In `index.html`, search for `var AMAZON` and paste the URLs:

```js
var AMAZON={vitc:'',mct:'',store:''};
```

| Key | Paste this URL |
|---|---|
| `vitc` | Liposomal Vitamin C product page on Amazon |
| `mct` | Organic MCT Oil product page on Amazon |
| `store` | lifedose storefront on Amazon |

While a URL is empty, its button leads to on-page product information.
Once filled, the button opens that page in a new tab. Update the corresponding button label to indicate that it opens Amazon.

## 2. Shop buttons

| Where on the page | Button | `data-buy` | Destination |
|---|---|---|---|
| Top navigation (desktop) | Shop Now | empty | Storefront |
| Mobile menu | Shop Now | empty | Storefront |
| "Everyday Efficacy" frame | Shop Now | empty | Storefront |
| Formula section, Vitamin C tab | Shop Liposomal Vitamin C | `tab` | Vitamin C product page |
| Formula section, MCT tab | Shop Organic MCT Oil | `tab` | MCT Oil product page |
| Our story | Shop Now | empty | Storefront |
| Product card: Organic MCT Oil | Shop Now | `mct` | MCT Oil product page |
| Product card: Liposomal Vitamin C | Shop Now | `vitc` | Vitamin C product page |
| Range banner | Shop the range | `store` | Storefront |

An empty `data-buy` goes to the storefront.

## 3. On-page links (already working)

| Where | Link | Scrolls to |
|---|---|---|
| Hero banner, main button (both frames) | Explore the range | Products section |
| Closing video banner | Explore the range | Products section |
| "Everyday Efficacy" frame | See the formulas | Formula section |
| Navigation, menu and footer columns | Section names | Matching section |

## 4. Social links (already set, please confirm)

| Icon | URL |
|---|---|
| Instagram | https://www.instagram.com/lifedoseofficial/ |
| Facebook | https://www.facebook.com/mylifedoseofficial |
| TikTok | https://www.tiktok.com/@lifedoseofficial |

## 5. Still placeholders

- Footer: Contact, Shipping and FAQ pages.
- Footer: newsletter sign-up form is not connected to an email service.
- Announcement bar text.

## 6. Replace before launch

- Review cards: names, text, photos and videos are samples, not from real customers. Replace them with real, consented reviews, then remove the "Design preview" line under the heading.
- Add the approved compliance disclaimer. The "Mind*" claim has an asterisk with nothing to point to.
- Add study references in the "Science-backed" card and the science wording in the formula section.

## 7. Products carousel: coming soon cards

The Products section is a carousel (arrows, trackpad, drag and mouse wheel). After the two live products it has four cards with a blurred image and a disabled "Coming Soon" button: Creatine HCL, Organic Beetroot, NMN and Milk Thistle. They have no links yet. When one launches, swap its blurred image in `assets/soon-*.jpg` for the real photo, change the `<button class="btn soonbtn" disabled>` to a normal `<a class="btn" data-buy="...">Shop Now</a>`, and add its URL to the `AMAZON` list.
