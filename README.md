# Trajecta

"Don't match titles. Match trajectories."

Trajecta is a front end for career intelligence built on skill evidence. A person describes themselves, a company describes a role, and each side gets a skill map, market signals and a next step.

![The talent profile: switching to the Market tab and scrolling down to a map of Europe coloured by demand](docs/images/demand-map.webp)

It is a prototype, and worth knowing before you type your life story into it: nothing analyses your text. The description stays in `sessionStorage` and the result is the same sample data for everyone, from `app/_config.ts` and the `data.ts` files under `components/trajecta`. The salaries, percentages and demand zones are placeholders to show what the product would say.

## The two paths

![Landing page with the headline "Don't match titles. Match trajectories." next to a preview card with role fit and gap scores](docs/images/home.webp)

Start at `/analysis` and say who you are.

As talent you get a skill identity: skills grouped into technical, domain and soft, the evidence behind them, best-fit roles, what to learn next and the European demand map above. The Companies tab is still empty.

As a company you get role intelligence instead: the extracted profile, how scarce it is, adjacent talent pools and suggestions to sharpen the job description.

![Company view for a Frontend Developer role, with skill groups and market signals such as time to hire](docs/images/company.webp)

## Run it

```sh
cd web
pnpm install
pnpm dev
```

Then open http://localhost:3000. No environment variables, no database.

`pnpm typecheck` and `pnpm check` (Biome) are there for when you change something.

## Inside

Next.js 16 with the App Router, React 19, Tailwind 4, Framer Motion and Radix.

The demand map is plain SVG, with no mapping library. `public/europe.svg` works as a mask, and each city is an ellipse with a radial gradient, coloured by demand level. Adding a city is one line in `components/trajecta/profile/talent/market-tab/data.ts`, as long as you're happy placing it by `cx` and `cy` by eye.
