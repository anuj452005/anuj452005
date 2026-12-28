# Visual GitHub Profile Design

## Intent

Turn the GitHub profile front page into a designed, memorable portfolio without relying on generic developer-template decoration. GitHub's sanitized Markdown is the publishing medium; original local SVG artwork provides the visual system.

## References

- Anurag Hazra's profile: strong owned header and clear project grouping; do not reuse its third-party statistics cards.
- Rafaella Ballerini's profile: visual identity and concise social navigation; avoid the icon wall.
- Sindre Sorhus's profile: unmistakable personality; replace retro GIF clutter with restrained original artwork.
- README Studio's generated examples: independently linked cards, accessible alternatives, and backgrounds that work on both GitHub themes; use as a technical reference, not as generated output.
- The supplied resume image: add FlowForge and the real-time chat application, and broaden the verified skills list.

## Goals

- Create a warm editorial header with original systems-inspired line art.
- Feature ReCall as a large product panel with its actual architecture and proof points.
- Add coordinated panels for FlowForge, the real-time chat application, Apex CLI, and SANKET.
- Use concise, natural writing rather than resume-length bullet lists.
- Keep source, demo, architecture, social, and competitive-programming links easy to find.
- Provide descriptive alt text, SVG title/description elements, and painted backgrounds for light and dark GitHub themes.

## Non-goals and anti-goals

- No animated typing, neon gradients, generic robot art, badge walls, tracking counters, or third-party stat cards.
- No copied profile artwork, text, identity, or layouts from reference profiles.
- No custom CSS or JavaScript dependency; GitHub will not run them in a profile README.
- No fabricated repository URL for FlowForge; none was found in the public repository list.
- No changes to ReCall application code.

## Visual direction

Use warm paper (`#F4F0E8`), ink (`#17231F`), deep green (`#214E41`), muted orange (`#DF7355`), sage (`#A9C2B2`), and pale blue (`#DCE7E5`). Favor crisp borders, editorial typography, small annotations, and hand-drawn-style paths over glows and gradients.

## Page structure

1. Full-width profile header with name, role, current experience, location, and original line art.
2. A short personal introduction about building reliable, useful systems.
3. ReCall as a full-width clickable panel.
4. Four remaining projects in a two-column visual grid.
5. A compact technical toolbox using the supplied resume technologies.
6. Competitive-programming and contact links.
7. A quiet illustrated footer.

## Verification

Parse every SVG as XML and reject scripts or external asset references. Render the SVGs to PNG for visual inspection. Lint the Markdown, check all local assets and public links, and render through GitHub's GFM API to confirm the public entry point contains the artwork and links.
