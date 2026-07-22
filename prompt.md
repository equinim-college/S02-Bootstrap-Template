# 🚀 Bootstrap Website Builder

You're about to build a **real website for a real business**. This isn't a template — you'll customize everything from scratch using Bootstrap.

## 📋 What You Need

Before you start, gather these details:

1. **Business Name** — What's the company called?
2. **What They Do** — Products? Services? Both?
3. **Location** — Where are they based?
4. **The Rogue Request** — This is where you get creative. Maybe:
   - "Make it lime green and confusing"
   - "Every button should be huge"
   - "Make it look like a 90s website (but responsive)"
   - "Include at least 3 pictures of dogs"
   - "Make it dark mode and edgy"

---

## 💬 How to Ask the Agent

Open VS Code's **Copilot Chat** (Cmd+Shift+I on Mac, Ctrl+Shift+I on Windows) and type:

```
Make a website for [BUSINESS NAME] who are [SERVICES/PRODUCTS] provider in [LOCATION].
And also: [YOUR ROGUE REQUEST]
```

**Example:**

```
Make a website for "Fuzzy Paws Pet Grooming" who are a pet grooming service provider
in Subiaco, Perth. And also: make the hero section look like a dog has exploded with
confetti and there should be glitter text.
```

The agent will generate:
- ✅ Updated `index.html` with Bootstrap components
- ✅ Updated `styles.css` with custom colours and Google Fonts
- ✅ New `README.md` with badges, resources, and a funny presentation script
- ✅ A folder structure that's easy to navigate

---

## 🎨 What Bootstrap Components You'll Get

Depending on the business, the agent might use:

| Component | What It Does | When Used |
|-----------|------------|-----------|
| **Navbar** | Top navigation bar (sticky, with logo) | Every site |
| **Hero Section** | Big banner at the top with headline + CTA button | First thing people see |
| **Cards** | Content boxes with images, text, and buttons | Services, products, team |
| **Buttons** | Clickable things (primary, secondary, success, danger) | Forms, CTAs, actions |
| **Forms** | Input fields for contact or newsletter signup | Contact sections |
| **Grid/Columns** | Layout system (1 col, 2 col, 3 col on desktop) | Responsive design |
| **Carousel** | Image slider (auto-rotating or manual) | Photo galleries |
| **Badges** | Small labels or tags | Pricing tiers, features |
| **Alerts** | Important messages or announcements | Special offers |
| **Footer** | Bottom section with links and info | Copyright, contact |
| **Modals** | Pop-up windows | Signup forms, galleries |
| **Accordion** | Expandable sections | FAQs, pricing plans |

---

## 🎯 File Structure After Generation

```
your-project/
├── index.html          ← Your website (Bootstrap + custom content)
├── styles.css          ← Custom colours & Google Fonts links
├── README.md           ← Project docs + resources + presentation script
└── images/             ← (if needed) place company/product photos here
```

---

## 🎨 Colours & Fonts

The agent will pick **2-3 colours** that match the business vibe:

- **Primary Colour** — Main brand colour (buttons, headings, accents)
- **Secondary Colour** — Lighter shade (backgrounds, borders)
- **Accent Colour** — For highlights (CTAs, alerts)

**Google Fonts** links are included at the top of `styles.css`. Click them to preview and copy the name into your project. No need to download — they load from the web.

---

## 🔍 Key Things in Your Files

### In `index.html`:
- **Comments explain each section** — Hero, Services, Team, Contact, Footer
- **Bootstrap classes do the heavy lifting** — responsive grids, spacing, sizing
- **Links to MDN/W3Schools** — if you get stuck on a tag or property
- **Placeholder images** — use [placehold.co](https://placehold.co) temporarily, then swap with real photos

### In `styles.css`:
- **Google Fonts import** at the top (with clickable link to preview)
- **Custom colour variables** (CSS custom properties / `var(--primary-color)`)
- **Responsive breakpoints** — Bootstrap handles the small stuff, CSS adds polish
- **Links to Dev.to articles** — explains the "why" behind design decisions

### In `README.md`:
- **Title & description** — what the business does
- **Badges** — tech stack, status, links
- **Setup instructions** — how to open/view the file
- **Bootstrap components used** — quick reference to what's on the page
- **Resources** — links to component docs for tweaking
- **Presentation script** — one hilarious paragraph you'll read aloud in class 😂

---

## 📝 Presentation Script

This is the **star of the show**. The agent generates a stupidly funny, 1-paragraph script you'll memorise and deliver when presenting your site.

**It always:**
- Starts serious, then gets absolutely ridiculous
- References the business AND the rogue request
- Includes a bad pun or weird tangent
- Makes your classmates laugh
- Ends with something completely unrelated

**Real example:**
> *"So today we're looking at Fuzzy Paws Pet Grooming, a premium dog spa in Subiaco, where they give your poodle a blowout that'd make a salon jealous. We built this with Bootstrap, which is basically the Occam's Razor of CSS frameworks — it does what you tell it to, and we told it to put confetti everywhere. The site is fully responsive, which means on your phone it looks like a dog exploded, and on desktop it looks like two dogs exploded. We used Raleway for headings because it's bold, we used Open Sans for body text because it's not, and we used Comic Sans nowhere because we're not animals. The buttons are the size of dinner plates because Grandma's visiting and she can't see good. If you scroll down, you'll find a contact form that doesn't actually send anything because we're cowards, and a carousel of dogs being pampered that auto-rotates every 2 seconds, which is exactly how long it takes me to get bored. Anyway, that's the website. It's alive. It's green. It's glittery. Fuzzy Paws is probably going to hire us now. Questions?"*

---

## ⚡ Quick Tips

1. **Start simple** — Hero + Services + Contact. Add fancy stuff later.
2. **Use Bootstrap grid** — `<div class="row"><div class="col-md-6">` is your best friend.
3. **Keep images small** — Use [TinyPNG](https://tinypng.com) to squash file size.
4. **Test on your phone** — Open `index.html` on your mobile to see responsive breakpoints.
5. **View Page Source** — Right-click → View Page Source to learn how it's built.
6. **Don't memorise Bootstrap** — Use [Bootstrap docs](https://getbootstrap.com/docs) and search for what you need.
7. **Colour contrast matters** — Make sure text is readable. [WebAIM](https://webaim.org/resources/contrastchecker/) has a checker.

---

## 🚀 Next Steps

1. **Know your business** — Business name, what they do, location, rogue request
2. **Open Copilot Chat** in VS Code
3. **Ask the agent to build it**
4. **Tweak colours/text** in `styles.css` and `index.html` if needed
5. **Add real images** when you have them (swap `<img src="https://placehold.co/…">`)
6. **Memorise the presentation script** 🎤
7. **Present to the class** and enjoy the laughs

---

## 📚 Resources

These links are also in your `styles.css` and `README.md`:

- **Bootstrap Docs:** https://getbootstrap.com/docs
- **MDN HTML Elements:** https://developer.mozilla.org/en-US/docs/Web/HTML/Element
- **CSS Properties:** https://developer.mozilla.org/en-US/docs/Web/CSS
- **Google Fonts:** https://fonts.google.com
- **Colour Picker:** https://htmlcolorcodes.com
- **Image Compression:** https://tinypng.com
- **Placeholder Images:** https://placehold.co
- **Icon Library:** https://icons.getbootstrap.com
- **W3Schools Tutorials:** https://www.w3schools.com
- **Dev.to CSS Tips:** https://dev.to/t/css
- **Contrast Checker:** https://webaim.org/resources/contrastchecker/

---

## ✨ That's It!

You've got a starter template. The agent does the building. You do the presenting.

Now go make something beautiful (or hilariously broken). Either way, it's gonna be fun.

**— Built by Equinim College Perth, Intake [YOUR INTAKE NUMBER]**
