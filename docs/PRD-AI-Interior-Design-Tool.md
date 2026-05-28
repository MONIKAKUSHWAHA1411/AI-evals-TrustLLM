# Product Requirements Document
## AI-Powered 2D & 3D Interior Design Tool for Designers

| Field   | Value          |
|---------|----------------|
| Version | 1.1 (Draft)    |
| Date    | May 25, 2026   |
| Owner   | Monika         |
| Status  | Initial Draft  |

---

## 1. Overview

### 1.1 Product Summary

A responsive web application that lets interior designers either draw a 2D floor plan from scratch or upload an existing one, then instantly generate AI-powered, walkthrough-ready 3D interior designs. Designers present these to clients in live meetings, rotating and panning the space with a single hand-swipe gesture — the way they sketch ideas on paper today, but fully rendered and dimensioned in real units (square yards, square feet, or square meters).

### 1.2 Problem Statement

Interior designers currently use one tool to draft 2D plans (AutoCAD, SketchUp) and another to build 3D mockups, often spending 8–20 hours before they can show a client what a space will look like. The result: long pitch cycles, expensive revisions, and clients who can't visualize the design until it's nearly final. Designers in markets like India, the UK, and the Middle East also need plot measurements in square yards or square meters, not just square feet — something most Western tools handle poorly.

### 1.3 Goal

Reduce time from "plot dimensions in hand" to "client-ready 3D walkthrough" from days to under 10 minutes, in one unified tool that handles 2D drafting, accurate measurements, and AI-generated 3D — well enough to win the project.

### 1.4 Target User

- **Primary:** Independent interior designers and small studios (1–10 person firms) pitching residential or small commercial projects.
- **Secondary:** The designer's client, viewing the design alongside the designer or via a shared link.

---

## 2. Goals & Success Metrics

### 2.1 Business Goals

- Become the go-to pitch tool for independent interior designers
- Convert free-trial designers to paid subscriptions
- Generate shareable client links that drive organic acquisition
- Support international markets with proper unit handling from day one

### 2.2 Success Metrics

| Metric                                      | Target (6 months post-launch)         |
|---------------------------------------------|---------------------------------------|
| Time from plan ready to first 3D render     | Under 3 minutes                       |
| Designer activation (first design generated)| 60% of signups                        |
| Free-to-paid conversion                     | 8–12%                                 |
| Designs shared with clients                 | 70% of paid users monthly             |
| Rotation/swipe interaction smoothness       | 60fps on mid-range phones             |
| NPS from designers                          | 40+                                   |

---

## 3. Scope (v1)

### 3.1 In Scope

- **2D plan creation:** draw rooms, walls, doors, windows on a grid canvas with snap-to-grid
- **2D plan upload:** import an existing floor plan (image or PDF), AI parses it into editable elements
- **Measurement system:** support square yards, square feet, and square meters, with one-tap switching
- **Plot setup:** designer enters total plot area (e.g., "200 sq yd") and the canvas scales accordingly
- **Auto-calculations:** per-room area, total built-up area, carpet area, all live-updating as the plan changes
- **AI 3D generation:** convert the 2D plan into a furnished 3D model with style presets
- **Rotational hand-swipe 3D viewer:** horizontal swipe to rotate, pinch to zoom, two-finger pan
- **Day/night lighting toggle**
- **Multiple design variations:** 2–3 style options per room
- **Sharing:** view-only link for clients, with optional password and expiry
- **Designer account:** project library, profile, project search

### 3.2 Out of Scope (v1)

- Construction-grade architectural output (CAD export, structural specs)
- VR or AR headset support
- Bill of materials / vendor sourcing
- Client commenting on shared views
- Team collaboration (multi-designer projects)
- Custom 3D model import
- Manual furniture drag-and-drop in 3D (the AI handles placement in v1)

### 3.3 Future Considerations

- Manual furniture editing and material swaps in 3D
- AR mode for on-site visualization
- Furniture marketplace integration
- Client feedback and approval workflow
- Team and studio plans
- CAD/DXF export for handing off to contractors

---

## 4. User Stories

**Designer — drafting a plan from scratch**
> As a designer, I want to draw a 2D floor plan for a 250 sq yd plot directly in the app and have it show me real-time area calculations per room, so I don't have to use a separate CAD tool just to mock up a layout.

**Designer — working from a client's existing plan**
> As a designer, I want to upload a client's floor plan PDF and have the app convert it into an editable 2D layout, so I can make tweaks without redrawing everything.

**Designer — unit switching**
> As a designer working with clients in multiple regions, I want to toggle between square yards, square feet, and square meters with one tap, so I can speak in whichever unit the client thinks in.

**Designer — generating 3D from 2D**
> As a designer, I want to hit "generate 3D" on my finished 2D plan and get a furnished walkthrough in under 3 minutes, so I can show a client the concept in our first meeting.

**Designer — live client meeting**
> As a designer, I want to swipe through a 3D room on my tablet while sitting with a client, so they can see what the space will feel like and react in real time.

**Designer — generating options**
> As a designer, I want to generate 2–3 style variations of the same room, so I can read the client's reaction and steer the conversation toward what they actually want.

**Client — viewing the design**
> As a client, I want to swipe around the 3D view on my phone, so I can get a feel for the space without needing the designer to walk me through it.

---

## 5. Functional Requirements

### 5.1 Plot & Measurement Setup

- Designer enters plot dimensions: either total area (e.g., 200 sq yd) or length × width (e.g., 40 ft × 45 ft)
- Supported units: square yards (sq yd), square feet (sq ft), square meters (sq m); linear units in feet, meters, or yards
- Unit toggle: global setting, switchable at any time; all measurements re-display instantly
- Conversion reference: 1 sq yd = 9 sq ft = 0.836 sq m, applied consistently
- Display: show both primary and secondary unit on hover (e.g., "200 sq yd / 1,800 sq ft")

### 5.2 2D Plan Editor

- **Canvas:** infinite-pan grid with configurable snap (default 1 ft / 0.3 m)
- **Tools:** draw wall, draw room (rectangle/polygon), place door, place window, label room
- **Room labeling:** tag each room (living, bedroom, kitchen, bath, etc.) from a dropdown or custom
- **Live measurements:** each room shows area in the active unit; total built-up area shown in canvas header
- **Editing:** drag walls to resize, delete rooms, undo/redo, duplicate room
- **Validation:** warns if rooms overlap, walls don't connect, or total exceeds plot area

### 5.3 2D Plan Upload (AI-Assisted)

- Accept JPG, PNG, PDF (single page); max 20 MB
- AI auto-detects rooms, walls, doors, windows from the uploaded image
- Designer confirms or corrects room labels and dimensions before proceeding
- Result lands in the 2D editor as editable elements, not a static image
- Fallback: manual tracing tool if AI detection confidence is low

### 5.4 AI 3D Generation

- **Style presets:** minimum 6 at launch — modern, minimalist, Scandinavian, traditional, industrial, boho
- **Optional inputs:** color palette, budget tier (entry / mid / luxury), room purpose
- **Generation time:** under 90 seconds per room
- **Variations:** 2–3 alternatives per room
- **Source of truth:** the 2D plan dimensions — 3D model must match the plan's measurements

### 5.5 3D Viewer (Core Feature)

- **Rotational hand swipe:** horizontal swipe rotates around the room's center; works on touch and mouse drag
- Pinch-to-zoom and scroll-to-zoom
- Two-finger drag to pan
- Day/night lighting toggle
- Room switcher: jump between rooms in the same plan
- 60fps target on devices from the last 3 years; 30fps floor on low-end mobile
- Progressive loading: low-res first, then refines

### 5.6 Sharing

- One-click shareable link per project
- Link opens read-only viewer with the same swipe controls
- Optional password protection
- Optional expiration date

### 5.7 Designer Account & Project Library

- Email signup and Google OAuth
- Forgot password flow
- Project list with thumbnails, last edited date, plot area
- Search by client name or date
- Delete and duplicate projects

---

## 6. Non-Functional Requirements

### 6.1 Performance

- 2D plan upload parsing: under 30 seconds
- First room rendered in 3D: under 90 seconds from "generate"
- 2D editor: instant response to draw and drag (under 16ms frame time)
- 3D viewer: 60fps target, 30fps floor on low-end mobile
- Initial page load: under 3 seconds on 4G

### 6.2 Responsiveness

- Single responsive web app covering 320px to 4K
- Touch-first interactions with full mouse and keyboard parity on desktop
- Works in landscape and portrait on phones and tablets
- Tablet (iPad-class) is a first-class device — designers will use it for in-person pitches

### 6.3 Browsers

- Chrome, Safari, Edge, Firefox (latest 2 versions)
- iOS Safari 15+, Chrome Android (latest 2 versions)
- WebGL 2.0 required, with a graceful fallback message otherwise

### 6.4 Accessibility

- WCAG 2.1 AA for non-3D surfaces
- Keyboard navigation for project library, settings, sharing
- 3D viewer accessibility limited by medium; static image fallback provided

### 6.5 Privacy & Security

- Floor plans and renders are private to the designer by default
- Shared links use unguessable tokens
- GDPR-compliant data deletion on account close
- Designer owns generated content

---

## 7. Technical Considerations

### 7.1 Suggested Stack

- **Frontend:** React with Tailwind; Three.js (or React Three Fiber) for 3D; Konva or Fabric.js for the 2D canvas
- **Backend:** Node.js or Python API layer
- **AI pipeline:** (1) floor plan parsing via computer vision, (2) 2D-to-3D conversion using a curated asset library + AI layout/style/material selection
- **Storage:** cloud object storage for plans and rendered scenes
- **Auth:** OAuth + email/password

### 7.2 Key Technical Risks

| Risk | Mitigation |
|------|-----------|
| AI 3D generation quality: bad renders kill designer trust | Hybrid pipeline using a curated furniture asset library with AI-driven layout and material choice, rather than pure text-to-3D |
| Floor plan diversity: hand-drawn, photographed, and CAD-grade plans all look different | Clear designer correction step before generation |
| 2D editor accuracy: designers care about real dimensions | Numeric input alongside drag-to-resize, strict unit conversion testing |
| Mobile 3D performance: Three.js on mid-range Android can struggle | Aggressive LOD, texture compression, optional lite rendering mode |

---

## 8. Open Questions

1. **Build vs. integrate AI:** in-house generation pipeline, or partner with an existing 3D-gen API?
2. **Pricing model:** per-seat subscription, per-project credits, or hybrid?
3. **Default unit:** should the app default to the unit based on the user's region (sq yd for India, sq ft for US, sq m for EU)?
4. **Asset library scope:** how many furniture pieces and materials do we need at launch to feel non-repetitive across styles?
5. **Quality bar:** where's the line where designers stop using their old tools?
6. **Free trial structure:** unlimited time with watermarks, or 14-day full access?

---

## 9. Rough Milestones

| Phase         | Focus                                                                                               | Approx. Duration |
|---------------|-----------------------------------------------------------------------------------------------------|------------------|
| 0. Discovery  | Designer interviews (10+), competitive teardown, AI prototype feasibility                           | 3–4 weeks        |
| 1. MVP        | 2D editor (with unit system), single-style 3D generation, basic 3D viewer                          | 10–12 weeks      |
| 2. Beta       | Plan upload (AI parsing), style variations, sharing, account system; closed beta with 20–30 designers | 8–10 weeks    |
| 3. v1 Launch  | Polish, pricing, performance, public launch                                                         | 4–6 weeks        |

---

## 10. Appendix

### 10.1 Unit Conversion Reference

| From    | To     | Multiplier |
|---------|--------|-----------|
| 1 sq yd | sq ft  | 9         |
| 1 sq yd | sq m   | 0.836     |
| 1 sq ft | sq m   | 0.0929    |
| 1 sq m  | sq ft  | 10.764    |
| 1 sq m  | sq yd  | 1.196     |

### 10.2 Competitive Reference Points

- **Planner 5D, Homestyler** — consumer DIY
- **SketchUp, AutoCAD, Revit** — pro, not AI-first, no 3D generation
- **Spacely AI, Collov AI, REimagine Home** — AI staging, image-based, not interactive 3D, no 2D editor

### 10.3 Glossary

| Term        | Definition                                                                 |
|-------------|---------------------------------------------------------------------------|
| Plot        | The physical land or floor area being designed                            |
| Built-up area | Total floor area including walls                                       |
| Carpet area | Usable internal floor area, excluding walls                               |
| Variation   | An alternative AI-generated design for the same room                     |
| LOD         | Level of detail; progressive quality scaling in 3D rendering              |
