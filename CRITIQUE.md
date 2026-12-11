Observations: index.html referenced your-framework.css, so the framework did not load.
Impact: Styles and tokens were unavailable.
Fix: Link framework.css and add tokens.css.
Most items were not center alligned on the website, buttons were not working.
TAB button would not work earlier
Accordian was not in this at all. NAVbar woas not implimented into this.
FIX: ADDed navbar, center allignment, tokens.css, alert notification, can now scroll through with TAB button
Buttons used browser-default link styling
Observation → Hero and event links had no .btn classes.
Impact: Primary and secondary actions were not visually distinct.
Fix: Add .btn, .btn--secondary, and .btn--small.
Events were not styled as cards
Observation: Event <article> elements lacked card classes.
Impact: Events did not share a consistent component design.
Fix: Add .card, .card__image, .card__header, and .card__body. (Framework)