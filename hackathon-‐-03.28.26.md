# topia design hackathon - march 28-29

## setup
claude code can help you with this btw. but if you do wanna use terminal to get this on ur computer, then here's how:

jah, your branch is updated with main. pull before you start:
```bash
git checkout jah && git pull origin jah
```

tash, you too:
```bash
git checkout tash && git pull origin tash
```

then `npm install && npm run dev` and open localhost:3000

commit often so nothing gets lost:
```bash
git add . && git commit -m "design: [what you did]" && git push origin [your-branch]
```

---

## one thing to keep in mind

platform shows user-generated content so whatever you design has to work as a cohesive system. a world with 1 image and a world with 20 images should both look good. (i.e. a profile with a short bio and a profile with a long one should feel the same)

if you change a button, card layout, or spacing pattern on one page, make sure it's consistent everywhere. global styles are in `app/globals.css`, use those when you can. since you are vibecoding, just make sure that you are prompting for consistent global styles, OR specify if a styling change is exclusive to just one component

---

## 1. pull inspo (~1 hr)

pay attention to: cards/grids, hover effects, animations, color, how user content looks polished even when it varies a lot.

while you're grabbing inspo, please share links or screenshots in figma (or wherever you're tracking) - i wanna see!

---

## 2. audit the platform (~1-2 hrs)

go through every page and take notes plz!!

pages to hit:
- `/` landing page, this is the big one
- `/worlds` galaxy view
- `/worlds/[slug]` world detail
- `/events` and `/events/[slug]`
- `/resources/tools` and `/resources/grants`
- `/profile/[username]`
- `/dashboard` and all the sub-pages, create world, create event, world management
- `/about`, `/waitlist`

things to check: consistency across buttons/cards/fonts, spacing, empty states, mobile, dark mode vs light mode.

---

## 3. build

### landing page (prio!!!!)
files: `app/components/HomepageSections.tsx` + `app/page.tsx` (again claude code should be able to identify this, but just incase)

- [ ] hero section and cta
- [ ] scroll flow through worlds, tools, events, community
- [ ] typography, spacing, color, backgrounds, transitions
- [ ] mobile

### first-time user flow (think helpers!)

- [ ] homepage to signup, what happens after they sign up
- [ ] discovery, how they find worlds, events, people
- [ ] first engagement, follow, rsvp, join a world
- [ ] path to creating a world or hosting an event

prototype any of this or write up the ideal flow.

### aesthetics / effects / new features

- [ ] hover states and micro-interactions on cards, buttons, links
- [ ] page transitions and loading animations
- [ ] world detail pages
- [ ] event pages, rsvp experience, host display, location
- [ ] profile pages
- [ ] dashboard
- [ ] forms for create world / create event
- [ ] nav and mobile menu
- [ ] anything else you think is missing, onboarding, discover page, notifications, etc.

### colors for reference 
(these might have changed in jah's branding guide - this is just what i've had)
`#FF5C34` red-orange · `#e4fe52` yellow-green · `#4F46FF` electric blue · `#FF5BD7` hot pink · `#00FF88` neon green · `#1a1a1a` near black · `#f5f0e8` warm beige

### fonts
**basement grotesque** (`font-display`) for headers · **gt zirkon / space mono** (`font-mono`) for everything else

---

## documenting changes

if you add a new feature or change something big, plz drop a short note in a `CHANGES.md` file on your branch. example:

```
- added onboarding modal after signup, felt like new users needed a starting point
- redesigned event cards to show host avatars and rsvp count
- changed landing page hero layout, moved cta above the fold
```

this is just for my reference when we review.

---

## new pages or big feature adds
* please document
* try to avoid using the database, prompt for either dummy data or static content to test
* tldr: specifically ask claude NOT to make any database or schema changes. use dummy data or static content for placeholders.