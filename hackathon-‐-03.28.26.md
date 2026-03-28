# topia design hackathon - march 28-29

## two ways to work

**option 1: new repo.** if you're building something standalone (landing page prototype, new component, experimenting with layouts/effects) → start a brand new project. this is the safest option because there's 0 risk of messing with the database. we can move your work into the main repo later.

**option 2: topia repo on your branch.** if you're editing existing pages or need to see changes in context with the real app. BE CAREFUL. read the database section below before you start and DO NOT let claude touch the database, schema, migrations, or API routes.

---

## setup (if using the topia repo)

claude code can help you with this btw. but if you do wanna use terminal to get this on ur computer, here's how:

jah, your branch is updated with main. pull before you start:
```bash
git checkout jah && git pull origin jah
```

tash - i set up a branch for you too and it's up-to-date:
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

if you change a button, card layout, or spacing pattern on one page, make sure it's consistent everywhere. global styles are in `app/globals.css`, use those when you can. since you are vibecoding, just make sure ur prompting for consistent global styles, OR specify if a styling change is exclusive to just one component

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

### first-time user flow (think helpers!!!)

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

---

## ⚠️ IMPORTANT: DO NOT touch the database (if going the branch route)

every time you prompt claude, include this:

> "do not modify the database schema, migrations, drizzle config, or any files in lib/db/ or drizzle/. use dummy data or hardcoded content for anything new."

seriously, every prompt. claude will try to create tables, add columns, write migrations, etc. if it thinks a feature needs it. DO NOT let it do that. use dummy data instead.

### when you'd need dummy data

p much any time ur designing something that normally pulls from the database. here are some examples:

**redesigning world cards or the worlds page:**
```tsx
const dummyWorlds = [
  { title: "solar collective", slug: "solar-collective", description: "a music production collective", imageUrl: "/placeholder.jpg", memberCount: 12 },
  { title: "frequency lab", slug: "frequency-lab", description: "experimental sound design", imageUrl: "/placeholder.jpg", memberCount: 8 },
  { title: "dream archive", slug: "dream-archive", description: "film and moving image", imageUrl: "/placeholder.jpg", memberCount: 23 },
]
```

**building an onboarding flow or welcome screen:**
```tsx
const dummyUser = {
  name: "maya",
  username: "mayaworld",
  avatarUrl: "/placeholder-avatar.jpg",
}
```

**redesigning event cards:**
```tsx
const dummyEvents = [
  { eventName: "frequency night", city: "brooklyn", date: "april 12, 2026", imageUrl: "/placeholder.jpg", rsvpCount: 45 },
  { eventName: "open studio", city: "los angeles", date: "april 20, 2026", imageUrl: "/placeholder.jpg", rsvpCount: 12 },
]
```

**working on profile pages:**
```tsx
const dummyProfile = {
  name: "kai",
  username: "kaibuilds",
  bio: "multidisciplinary artist and creative technologist based in london",
  avatarUrl: "/placeholder-avatar.jpg",
  roles: ["musician", "designer", "filmmaker"],
  tools: ["ableton", "figma", "blender"],
  followers: 134,
  following: 89,
}
```

**building a discover/explore page:**
```tsx
const dummyFeatured = {
  worlds: dummyWorlds,
  events: dummyEvents,
  creators: [
    { name: "sol", username: "solaris", avatarUrl: "/placeholder-avatar.jpg" },
    { name: "nia", username: "niacreates", avatarUrl: "/placeholder-avatar.jpg" },
  ],
}
```

if you're just changing styles or effects etc. on existing pages you prob won't need dummy data. this is only for when building something new or rearranging content display.

---

## colors for reference
(these might have changed in jah's branding guide - this is just what i've had)

`#FF5C34` red-orange · `#e4fe52` yellow-green · `#4F46FF` electric blue · `#FF5BD7` hot pink · `#00FF88` neon green · `#1a1a1a` near black · `#f5f0e8` warm beige

## fonts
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
* tldr: if using branch in topia repo - specifically ask claude NOT to make any database or schema changes. use dummy data or static content for placeholders.
