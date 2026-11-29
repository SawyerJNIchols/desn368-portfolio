# Build checklist · portfolio-landing-Nichols-f26

Mobile first, one breakpoint at 640px. Layer names are from the Figma file: the
`Mobile` and `Desktop` frames on the **Design** page, `Styles – type and color`
on **Styles**, and `Specs – offer, motion and breakpoint` on **Specs**.

Checked items are already built in the files in `portfolio.zip`
(`index.html`, `style.css`, `images/sawyer.jpg`).

---

## Phase 1 · Figma, due Monday November 30

- [x] **Offer, 4 points** — offer, call to action, three services and the work to show, written on Specs. *From: `Specs` › Offer.*
- [x] **Two frames, 8 points** — the whole page at 375 and at 1280, every part present in both. *From: `Design` › `Mobile`, `Desktop`.*
- [x] **Styles, 4 points** — two fonts, sizes in pixels, five colors with hex codes and jobs. *From: `Styles – type and color`.*
- [x] **Form and motion, 4 points** — the form drawn with labels and a focus state, plus transition, animation and breakpoint notes. *From: `Contact form`, `Field – Your name (focus)`, `Specs` › Transition / Animation / Breakpoint.*
- [ ] **Name the audience.** The offer reads "for any brand", and the brief says "everyone" is not an audience. Pick one, e.g. a local band, a student club, a friend's food truck. *From: `Specs` › Offer, and `Hero` › `h1`.*
- [ ] **Pick one call to action.** Specs still lists "Learn More" or "Explore". *From: `Specs` › Offer.*

---

## Set up

- [x] Project folder with the homepage file, one stylesheet and an images folder. *From: the brief, "What you're making".*
- [x] Load the two fonts from Google Fonts: Arapey (regular and italic) and Kumbh Sans (400 and 500). *From: `Styles – type and color` › Fonts.*
- [x] Write the five colors as CSS variables: background #FFFFFF, text #111111, accent #A84A1F, secondary #F1F0EC, success #2A7548. *From: `Styles – type and color` › Colors, and the `Colors` variables.*
- [x] Write the type sizes as variables at their mobile values: h1 40px, section headings 28px, titles 24px, body 16px, labels 16px, small 14px. *From: `Styles – type and color` › Sizes, and the text styles `H1/Mobile`, `H2/Mobile`, `H3`, `Body/Mobile`, `Label`, `Small`, `Link`.*
- [x] Base styles: page background, text color, body font and line height, heading font, and the single centered column with 20px side margins. *From: `Mobile` frame.*

## Structure

- [x] HTML for the whole page, one landmark per part, in order: Header, Hero, About, Services, Work, Contact, Footer. Each section has an id for the navigation to link to. *From: `Mobile` › top-level layers.*
- [x] Real words in place: offer, bio, services and form labels. *From: the text layers in `Mobile`, and `Specs` › Offer.*
- [ ] Replace my draft wording for the service and work descriptions with your own. *From: `Service 1–3` › `Description`, and each `Work – …` › `Description`.*

## Shared pieces

- [x] Pill tag, in two versions: outlined and solid white. *From: `Hero` › `Service tags` › `Tag`, and `Work` › `Image – Recipe` › `Tag`.*
- [x] Pill button, used twice. *From: `Hero` › `Call to action`, and `Contact form` › `Button`.*
- [x] Rounded gray tile, used twice. *From: `About tile` and `Contact tile`.*

## Mobile, section by section

- [x] **Header:** your name, then the navigation pill with four links below it. *From: `Mobile` › `Header` › `Name`, `Navigation`, `Nav link – About / Services / Work / Contact`.*
- [x] **Hero:** three service tags, the h1 with "any brand" in italic, the one line, and the call to action linking down to Work. *From: `Mobile` › `Hero` › `Service tags`, `h1`, `One line`, `Call to action`.*
- [x] **About:** heading, two bio paragraphs, then your photo with rounded corners and alt text. *From: `Mobile` › `About` › `About tile` › `Bio`, `Image of Sawyer`.*
- [x] **Services:** heading, then three ruled rows, each with a number, a title and a description. *From: `Mobile` › `Services` › `Service list` › `Service 1`, `Service 2`, `Service 3`.*
- [x] **Work:** heading, then four pieces stacked. Each has an image tile with a tag, a title, a short description and a link. *From: `Mobile` › `Work` › `Work grid` › `Work – Recipe`, `Work – Tribute`, `Work – Field guide`, `Work – EWU graphics`.*
- [ ] Swap each placeholder for a real image with alt text, and point each link at the real project. *From: `Image – Recipe / Tribute / Field guide / EWU graphics` and each card's `Link`.*
- [x] **Contact:** heading and intro, then the form with a label above each field (name, email, message) and the button, connected to Web3Forms. *From: `Mobile` › `Contact` › `Contact tile` › `Contact intro`, `Contact form`, `Field – Your name`, `Field – Your email`, `Field – What do you need made?`, `Button`.*
- [x] Focus style for the fields: the 2px accent outline. *From: `Field – Your name (focus)` › `Input (focus)`, and `Specs` › Form focus.*
- [x] **Footer:** ruled top edge, section links, link to your reflection, copyright, AI statement. *From: `Mobile` › `Footer` › `Footer content` › `Links`, `Link to reflection`, `Copyright`, `AI statement`.*

## Desktop, at 640px and wider

- [x] Add the one breakpoint and switch the sizes: h1 64px, section headings 40px, body 18px. *From: `Specs` › Breakpoint, and the text styles `H1/Desktop`, `H2/Desktop`, `Body/Desktop`.*
- [x] Widen the column to 1040px, centered. *From: `Desktop` frame (120px margins at 1280).*
- [x] **Header:** name on the left, navigation pill on the right, on one line. *From: `Desktop` › `Header`.*
- [x] **Hero:** larger spacing; h1 and one line keep a maximum width. *From: `Desktop` › `Hero`.*
- [x] **About:** bio beside the photo inside the tile. *From: `Desktop` › `About` › `About tile`.*
- [x] **Services:** each service becomes one row with three columns. *From: `Desktop` › `Services` › `Service list`.*
- [x] **Work:** two-column grid, two rows. *From: `Desktop` › `Work` › `Work grid` › `Row 1`, `Row 2`.*
- [x] **Contact:** intro beside the form inside the tile. *From: `Desktop` › `Contact` › `Contact tile`.*
- [x] **Footer:** links and copyright on the left, AI statement on the right. *From: `Desktop` › `Footer` › `Footer content`.*

## Motion

- [x] **Transition:** on hover and keyboard focus, the button goes from text color to accent and lifts 2px. Applied to both buttons. *From: `Specs` › Transition, and the `Button states` drawings.*
- [x] **Animation:** the h1 rises in once when the page loads. *From: `Specs` › Animation, applied to `Hero` › `h1`.*
- [x] Both movements turn off for visitors who ask for reduced motion. *From: `Specs` › Animation, "In the build".*

## Check before you turn it in

- [x] Compare the page with the frames at 375px and 1280px, and check nothing breaks near 640px. *(Rendered and compared at 375, 700 and 1280 — worth one more look in your own browser.) From: `Mobile` and `Desktop`.*
- [ ] Confirm body text against background at WebAIM (4.5 to 1 or better) and correct the figure on the Styles page if it differs. *The 18.88 to 1 now written there is my calculation, not a WebAIM result. From: `Styles – type and color` › Contrast.*
- [ ] Tab through the page: every link, field and button shows its focus outline. *From: `Input (focus)`.*
- [ ] Send a test message through the form. *From: `Contact form`.*
- [ ] Check every navigation link, work link and the reflection link goes somewhere real. *The four project links and the reflection link are still `#`. From: `Navigation`, the four `Link` layers, `Link to reflection`.*
- [ ] Rewrite the AI statement so it matches how you used AI. *From: `Footer` › `AI statement`.*
- [ ] Validate the HTML and CSS, then publish so the page replaces your homepage. *From: the brief.*
