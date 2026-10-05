# Bane's Lab Social Share — Anatomy — Bane's Lab

> A member holding 643 files, 3983 lines of code, 794 definitions and 224 call edges.

Canonical: https://banes-lab.com/anatomy/social-share

# The Anatomy

Source trees, walks and definitions

# Bane's Lab Social Share

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/infrastructure/banes-lab.social-share)

## Files

- [root](#folder-social-share)

- [cards](#folder-social-share-cards)

- [anatomy](#folder-social-share-cards-anatomy)

- [plugins](#folder-social-share-cards-anatomy-plugins)

- [anatomy.plugin.ts](#file-social-share-cards-anatomy-plugins-anatomy-plugin-ts)
- [architecture](#folder-social-share-cards-architecture)

- [plugins](#folder-social-share-cards-architecture-plugins)

- [architecture.plugin.ts](#file-social-share-cards-architecture-plugins-architecture-plugin-ts)
- [faq](#folder-social-share-cards-faq)

- [plugins](#folder-social-share-cards-faq-plugins)

- [faq.plugin.ts](#file-social-share-cards-faq-plugins-faq-plugin-ts)
- [generated](#folder-social-share-cards-generated)

- [anatomy-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-anatomy-w1080-h1080-square-generated-gif)
- [anatomy-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-anatomy-w1080-h1080-square-generated-mp4)
- [anatomy-w1080-h1080.square.generated.png](#file-social-share-cards-generated-anatomy-w1080-h1080-square-generated-png)
- [anatomy-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-anatomy-w1080-h1080-square-generated-webp)
- [anatomy-w1200-h630.og.generated.gif](#file-social-share-cards-generated-anatomy-w1200-h630-og-generated-gif)
- [anatomy-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-anatomy-w1200-h630-og-generated-mp4)
- [anatomy-w1200-h630.og.generated.png](#file-social-share-cards-generated-anatomy-w1200-h630-og-generated-png)
- [anatomy-w1200-h630.og.generated.webp](#file-social-share-cards-generated-anatomy-w1200-h630-og-generated-webp)
- [anatomy-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-anatomy-w1200-h674-x-generated-mp4)
- [anatomy-w1200-h675.x.generated.gif](#file-social-share-cards-generated-anatomy-w1200-h675-x-generated-gif)
- [anatomy-w1200-h675.x.generated.png](#file-social-share-cards-generated-anatomy-w1200-h675-x-generated-png)
- [anatomy-w1200-h675.x.generated.webp](#file-social-share-cards-generated-anatomy-w1200-h675-x-generated-webp)
- [anatomy-w270-h270.square.generated.gif](#file-social-share-cards-generated-anatomy-w270-h270-square-generated-gif)
- [anatomy-w270-h270.square.generated.mp4](#file-social-share-cards-generated-anatomy-w270-h270-square-generated-mp4)
- [anatomy-w270-h270.square.generated.png](#file-social-share-cards-generated-anatomy-w270-h270-square-generated-png)
- [anatomy-w270-h270.square.generated.webp](#file-social-share-cards-generated-anatomy-w270-h270-square-generated-webp)
- [anatomy-w300-h158.og.generated.gif](#file-social-share-cards-generated-anatomy-w300-h158-og-generated-gif)
- [anatomy-w300-h158.og.generated.mp4](#file-social-share-cards-generated-anatomy-w300-h158-og-generated-mp4)
- [anatomy-w300-h158.og.generated.png](#file-social-share-cards-generated-anatomy-w300-h158-og-generated-png)
- [anatomy-w300-h158.og.generated.webp](#file-social-share-cards-generated-anatomy-w300-h158-og-generated-webp)
- [anatomy-w300-h168.x.generated.mp4](#file-social-share-cards-generated-anatomy-w300-h168-x-generated-mp4)
- [anatomy-w300-h169.x.generated.gif](#file-social-share-cards-generated-anatomy-w300-h169-x-generated-gif)
- [anatomy-w300-h169.x.generated.png](#file-social-share-cards-generated-anatomy-w300-h169-x-generated-png)
- [anatomy-w300-h169.x.generated.webp](#file-social-share-cards-generated-anatomy-w300-h169-x-generated-webp)
- [anatomy-w540-h540.square.generated.gif](#file-social-share-cards-generated-anatomy-w540-h540-square-generated-gif)
- [anatomy-w540-h540.square.generated.mp4](#file-social-share-cards-generated-anatomy-w540-h540-square-generated-mp4)
- [anatomy-w540-h540.square.generated.png](#file-social-share-cards-generated-anatomy-w540-h540-square-generated-png)
- [anatomy-w540-h540.square.generated.webp](#file-social-share-cards-generated-anatomy-w540-h540-square-generated-webp)
- [anatomy-w600-h314.og.generated.mp4](#file-social-share-cards-generated-anatomy-w600-h314-og-generated-mp4)
- [anatomy-w600-h315.og.generated.gif](#file-social-share-cards-generated-anatomy-w600-h315-og-generated-gif)
- [anatomy-w600-h315.og.generated.png](#file-social-share-cards-generated-anatomy-w600-h315-og-generated-png)
- [anatomy-w600-h315.og.generated.webp](#file-social-share-cards-generated-anatomy-w600-h315-og-generated-webp)
- [anatomy-w600-h338.x.generated.gif](#file-social-share-cards-generated-anatomy-w600-h338-x-generated-gif)
- [anatomy-w600-h338.x.generated.mp4](#file-social-share-cards-generated-anatomy-w600-h338-x-generated-mp4)
- [anatomy-w600-h338.x.generated.png](#file-social-share-cards-generated-anatomy-w600-h338-x-generated-png)
- [anatomy-w600-h338.x.generated.webp](#file-social-share-cards-generated-anatomy-w600-h338-x-generated-webp)
- [anatomy-w810-h810.square.generated.gif](#file-social-share-cards-generated-anatomy-w810-h810-square-generated-gif)
- [anatomy-w810-h810.square.generated.mp4](#file-social-share-cards-generated-anatomy-w810-h810-square-generated-mp4)
- [anatomy-w810-h810.square.generated.png](#file-social-share-cards-generated-anatomy-w810-h810-square-generated-png)
- [anatomy-w810-h810.square.generated.webp](#file-social-share-cards-generated-anatomy-w810-h810-square-generated-webp)
- [anatomy-w900-h472.og.generated.mp4](#file-social-share-cards-generated-anatomy-w900-h472-og-generated-mp4)
- [anatomy-w900-h473.og.generated.gif](#file-social-share-cards-generated-anatomy-w900-h473-og-generated-gif)
- [anatomy-w900-h473.og.generated.png](#file-social-share-cards-generated-anatomy-w900-h473-og-generated-png)
- [anatomy-w900-h473.og.generated.webp](#file-social-share-cards-generated-anatomy-w900-h473-og-generated-webp)
- [anatomy-w900-h506.x.generated.gif](#file-social-share-cards-generated-anatomy-w900-h506-x-generated-gif)
- [anatomy-w900-h506.x.generated.mp4](#file-social-share-cards-generated-anatomy-w900-h506-x-generated-mp4)
- [anatomy-w900-h506.x.generated.png](#file-social-share-cards-generated-anatomy-w900-h506-x-generated-png)
- [anatomy-w900-h506.x.generated.webp](#file-social-share-cards-generated-anatomy-w900-h506-x-generated-webp)
- [architecture-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-architecture-w1080-h1080-square-generated-gif)
- [architecture-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-architecture-w1080-h1080-square-generated-mp4)
- [architecture-w1080-h1080.square.generated.png](#file-social-share-cards-generated-architecture-w1080-h1080-square-generated-png)
- [architecture-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-architecture-w1080-h1080-square-generated-webp)
- [architecture-w1200-h630.og.generated.gif](#file-social-share-cards-generated-architecture-w1200-h630-og-generated-gif)
- [architecture-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-architecture-w1200-h630-og-generated-mp4)
- [architecture-w1200-h630.og.generated.png](#file-social-share-cards-generated-architecture-w1200-h630-og-generated-png)
- [architecture-w1200-h630.og.generated.webp](#file-social-share-cards-generated-architecture-w1200-h630-og-generated-webp)
- [architecture-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-architecture-w1200-h674-x-generated-mp4)
- [architecture-w1200-h675.x.generated.gif](#file-social-share-cards-generated-architecture-w1200-h675-x-generated-gif)
- [architecture-w1200-h675.x.generated.png](#file-social-share-cards-generated-architecture-w1200-h675-x-generated-png)
- [architecture-w1200-h675.x.generated.webp](#file-social-share-cards-generated-architecture-w1200-h675-x-generated-webp)
- [architecture-w270-h270.square.generated.gif](#file-social-share-cards-generated-architecture-w270-h270-square-generated-gif)
- [architecture-w270-h270.square.generated.mp4](#file-social-share-cards-generated-architecture-w270-h270-square-generated-mp4)
- [architecture-w270-h270.square.generated.png](#file-social-share-cards-generated-architecture-w270-h270-square-generated-png)
- [architecture-w270-h270.square.generated.webp](#file-social-share-cards-generated-architecture-w270-h270-square-generated-webp)
- [architecture-w300-h158.og.generated.gif](#file-social-share-cards-generated-architecture-w300-h158-og-generated-gif)
- [architecture-w300-h158.og.generated.mp4](#file-social-share-cards-generated-architecture-w300-h158-og-generated-mp4)
- [architecture-w300-h158.og.generated.png](#file-social-share-cards-generated-architecture-w300-h158-og-generated-png)
- [architecture-w300-h158.og.generated.webp](#file-social-share-cards-generated-architecture-w300-h158-og-generated-webp)
- [architecture-w300-h168.x.generated.mp4](#file-social-share-cards-generated-architecture-w300-h168-x-generated-mp4)
- [architecture-w300-h169.x.generated.gif](#file-social-share-cards-generated-architecture-w300-h169-x-generated-gif)
- [architecture-w300-h169.x.generated.png](#file-social-share-cards-generated-architecture-w300-h169-x-generated-png)
- [architecture-w300-h169.x.generated.webp](#file-social-share-cards-generated-architecture-w300-h169-x-generated-webp)
- [architecture-w540-h540.square.generated.gif](#file-social-share-cards-generated-architecture-w540-h540-square-generated-gif)
- [architecture-w540-h540.square.generated.mp4](#file-social-share-cards-generated-architecture-w540-h540-square-generated-mp4)
- [architecture-w540-h540.square.generated.png](#file-social-share-cards-generated-architecture-w540-h540-square-generated-png)
- [architecture-w540-h540.square.generated.webp](#file-social-share-cards-generated-architecture-w540-h540-square-generated-webp)
- [architecture-w600-h314.og.generated.mp4](#file-social-share-cards-generated-architecture-w600-h314-og-generated-mp4)
- [architecture-w600-h315.og.generated.gif](#file-social-share-cards-generated-architecture-w600-h315-og-generated-gif)
- [architecture-w600-h315.og.generated.png](#file-social-share-cards-generated-architecture-w600-h315-og-generated-png)
- [architecture-w600-h315.og.generated.webp](#file-social-share-cards-generated-architecture-w600-h315-og-generated-webp)
- [architecture-w600-h338.x.generated.gif](#file-social-share-cards-generated-architecture-w600-h338-x-generated-gif)
- [architecture-w600-h338.x.generated.mp4](#file-social-share-cards-generated-architecture-w600-h338-x-generated-mp4)
- [architecture-w600-h338.x.generated.png](#file-social-share-cards-generated-architecture-w600-h338-x-generated-png)
- [architecture-w600-h338.x.generated.webp](#file-social-share-cards-generated-architecture-w600-h338-x-generated-webp)
- [architecture-w810-h810.square.generated.gif](#file-social-share-cards-generated-architecture-w810-h810-square-generated-gif)
- [architecture-w810-h810.square.generated.mp4](#file-social-share-cards-generated-architecture-w810-h810-square-generated-mp4)
- [architecture-w810-h810.square.generated.png](#file-social-share-cards-generated-architecture-w810-h810-square-generated-png)
- [architecture-w810-h810.square.generated.webp](#file-social-share-cards-generated-architecture-w810-h810-square-generated-webp)
- [architecture-w900-h472.og.generated.mp4](#file-social-share-cards-generated-architecture-w900-h472-og-generated-mp4)
- [architecture-w900-h473.og.generated.gif](#file-social-share-cards-generated-architecture-w900-h473-og-generated-gif)
- [architecture-w900-h473.og.generated.png](#file-social-share-cards-generated-architecture-w900-h473-og-generated-png)
- [architecture-w900-h473.og.generated.webp](#file-social-share-cards-generated-architecture-w900-h473-og-generated-webp)
- [architecture-w900-h506.x.generated.gif](#file-social-share-cards-generated-architecture-w900-h506-x-generated-gif)
- [architecture-w900-h506.x.generated.mp4](#file-social-share-cards-generated-architecture-w900-h506-x-generated-mp4)
- [architecture-w900-h506.x.generated.png](#file-social-share-cards-generated-architecture-w900-h506-x-generated-png)
- [architecture-w900-h506.x.generated.webp](#file-social-share-cards-generated-architecture-w900-h506-x-generated-webp)
- [faq-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-faq-w1080-h1080-square-generated-gif)
- [faq-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-faq-w1080-h1080-square-generated-mp4)
- [faq-w1080-h1080.square.generated.png](#file-social-share-cards-generated-faq-w1080-h1080-square-generated-png)
- [faq-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-faq-w1080-h1080-square-generated-webp)
- [faq-w1200-h630.og.generated.gif](#file-social-share-cards-generated-faq-w1200-h630-og-generated-gif)
- [faq-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-faq-w1200-h630-og-generated-mp4)
- [faq-w1200-h630.og.generated.png](#file-social-share-cards-generated-faq-w1200-h630-og-generated-png)
- [faq-w1200-h630.og.generated.webp](#file-social-share-cards-generated-faq-w1200-h630-og-generated-webp)
- [faq-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-faq-w1200-h674-x-generated-mp4)
- [faq-w1200-h675.x.generated.gif](#file-social-share-cards-generated-faq-w1200-h675-x-generated-gif)
- [faq-w1200-h675.x.generated.png](#file-social-share-cards-generated-faq-w1200-h675-x-generated-png)
- [faq-w1200-h675.x.generated.webp](#file-social-share-cards-generated-faq-w1200-h675-x-generated-webp)
- [faq-w270-h270.square.generated.gif](#file-social-share-cards-generated-faq-w270-h270-square-generated-gif)
- [faq-w270-h270.square.generated.mp4](#file-social-share-cards-generated-faq-w270-h270-square-generated-mp4)
- [faq-w270-h270.square.generated.png](#file-social-share-cards-generated-faq-w270-h270-square-generated-png)
- [faq-w270-h270.square.generated.webp](#file-social-share-cards-generated-faq-w270-h270-square-generated-webp)
- [faq-w300-h158.og.generated.gif](#file-social-share-cards-generated-faq-w300-h158-og-generated-gif)
- [faq-w300-h158.og.generated.mp4](#file-social-share-cards-generated-faq-w300-h158-og-generated-mp4)
- [faq-w300-h158.og.generated.png](#file-social-share-cards-generated-faq-w300-h158-og-generated-png)
- [faq-w300-h158.og.generated.webp](#file-social-share-cards-generated-faq-w300-h158-og-generated-webp)
- [faq-w300-h168.x.generated.mp4](#file-social-share-cards-generated-faq-w300-h168-x-generated-mp4)
- [faq-w300-h169.x.generated.gif](#file-social-share-cards-generated-faq-w300-h169-x-generated-gif)
- [faq-w300-h169.x.generated.png](#file-social-share-cards-generated-faq-w300-h169-x-generated-png)
- [faq-w300-h169.x.generated.webp](#file-social-share-cards-generated-faq-w300-h169-x-generated-webp)
- [faq-w540-h540.square.generated.gif](#file-social-share-cards-generated-faq-w540-h540-square-generated-gif)
- [faq-w540-h540.square.generated.mp4](#file-social-share-cards-generated-faq-w540-h540-square-generated-mp4)
- [faq-w540-h540.square.generated.png](#file-social-share-cards-generated-faq-w540-h540-square-generated-png)
- [faq-w540-h540.square.generated.webp](#file-social-share-cards-generated-faq-w540-h540-square-generated-webp)
- [faq-w600-h314.og.generated.mp4](#file-social-share-cards-generated-faq-w600-h314-og-generated-mp4)
- [faq-w600-h315.og.generated.gif](#file-social-share-cards-generated-faq-w600-h315-og-generated-gif)
- [faq-w600-h315.og.generated.png](#file-social-share-cards-generated-faq-w600-h315-og-generated-png)
- [faq-w600-h315.og.generated.webp](#file-social-share-cards-generated-faq-w600-h315-og-generated-webp)
- [faq-w600-h338.x.generated.gif](#file-social-share-cards-generated-faq-w600-h338-x-generated-gif)
- [faq-w600-h338.x.generated.mp4](#file-social-share-cards-generated-faq-w600-h338-x-generated-mp4)
- [faq-w600-h338.x.generated.png](#file-social-share-cards-generated-faq-w600-h338-x-generated-png)
- [faq-w600-h338.x.generated.webp](#file-social-share-cards-generated-faq-w600-h338-x-generated-webp)
- [faq-w810-h810.square.generated.gif](#file-social-share-cards-generated-faq-w810-h810-square-generated-gif)
- [faq-w810-h810.square.generated.mp4](#file-social-share-cards-generated-faq-w810-h810-square-generated-mp4)
- [faq-w810-h810.square.generated.png](#file-social-share-cards-generated-faq-w810-h810-square-generated-png)
- [faq-w810-h810.square.generated.webp](#file-social-share-cards-generated-faq-w810-h810-square-generated-webp)
- [faq-w900-h472.og.generated.mp4](#file-social-share-cards-generated-faq-w900-h472-og-generated-mp4)
- [faq-w900-h473.og.generated.gif](#file-social-share-cards-generated-faq-w900-h473-og-generated-gif)
- [faq-w900-h473.og.generated.png](#file-social-share-cards-generated-faq-w900-h473-og-generated-png)
- [faq-w900-h473.og.generated.webp](#file-social-share-cards-generated-faq-w900-h473-og-generated-webp)
- [faq-w900-h506.x.generated.gif](#file-social-share-cards-generated-faq-w900-h506-x-generated-gif)
- [faq-w900-h506.x.generated.mp4](#file-social-share-cards-generated-faq-w900-h506-x-generated-mp4)
- [faq-w900-h506.x.generated.png](#file-social-share-cards-generated-faq-w900-h506-x-generated-png)
- [faq-w900-h506.x.generated.webp](#file-social-share-cards-generated-faq-w900-h506-x-generated-webp)
- [grammar-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-grammar-w1080-h1080-square-generated-gif)
- [grammar-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-grammar-w1080-h1080-square-generated-mp4)
- [grammar-w1080-h1080.square.generated.png](#file-social-share-cards-generated-grammar-w1080-h1080-square-generated-png)
- [grammar-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-grammar-w1080-h1080-square-generated-webp)
- [grammar-w1200-h630.og.generated.gif](#file-social-share-cards-generated-grammar-w1200-h630-og-generated-gif)
- [grammar-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-grammar-w1200-h630-og-generated-mp4)
- [grammar-w1200-h630.og.generated.png](#file-social-share-cards-generated-grammar-w1200-h630-og-generated-png)
- [grammar-w1200-h630.og.generated.webp](#file-social-share-cards-generated-grammar-w1200-h630-og-generated-webp)
- [grammar-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-grammar-w1200-h674-x-generated-mp4)
- [grammar-w1200-h675.x.generated.gif](#file-social-share-cards-generated-grammar-w1200-h675-x-generated-gif)
- [grammar-w1200-h675.x.generated.png](#file-social-share-cards-generated-grammar-w1200-h675-x-generated-png)
- [grammar-w1200-h675.x.generated.webp](#file-social-share-cards-generated-grammar-w1200-h675-x-generated-webp)
- [grammar-w270-h270.square.generated.gif](#file-social-share-cards-generated-grammar-w270-h270-square-generated-gif)
- [grammar-w270-h270.square.generated.mp4](#file-social-share-cards-generated-grammar-w270-h270-square-generated-mp4)
- [grammar-w270-h270.square.generated.png](#file-social-share-cards-generated-grammar-w270-h270-square-generated-png)
- [grammar-w270-h270.square.generated.webp](#file-social-share-cards-generated-grammar-w270-h270-square-generated-webp)
- [grammar-w300-h158.og.generated.gif](#file-social-share-cards-generated-grammar-w300-h158-og-generated-gif)
- [grammar-w300-h158.og.generated.mp4](#file-social-share-cards-generated-grammar-w300-h158-og-generated-mp4)
- [grammar-w300-h158.og.generated.png](#file-social-share-cards-generated-grammar-w300-h158-og-generated-png)
- [grammar-w300-h158.og.generated.webp](#file-social-share-cards-generated-grammar-w300-h158-og-generated-webp)
- [grammar-w300-h168.x.generated.mp4](#file-social-share-cards-generated-grammar-w300-h168-x-generated-mp4)
- [grammar-w300-h169.x.generated.gif](#file-social-share-cards-generated-grammar-w300-h169-x-generated-gif)
- [grammar-w300-h169.x.generated.png](#file-social-share-cards-generated-grammar-w300-h169-x-generated-png)
- [grammar-w300-h169.x.generated.webp](#file-social-share-cards-generated-grammar-w300-h169-x-generated-webp)
- [grammar-w540-h540.square.generated.gif](#file-social-share-cards-generated-grammar-w540-h540-square-generated-gif)
- [grammar-w540-h540.square.generated.mp4](#file-social-share-cards-generated-grammar-w540-h540-square-generated-mp4)
- [grammar-w540-h540.square.generated.png](#file-social-share-cards-generated-grammar-w540-h540-square-generated-png)
- [grammar-w540-h540.square.generated.webp](#file-social-share-cards-generated-grammar-w540-h540-square-generated-webp)
- [grammar-w600-h314.og.generated.mp4](#file-social-share-cards-generated-grammar-w600-h314-og-generated-mp4)
- [grammar-w600-h315.og.generated.gif](#file-social-share-cards-generated-grammar-w600-h315-og-generated-gif)
- [grammar-w600-h315.og.generated.png](#file-social-share-cards-generated-grammar-w600-h315-og-generated-png)
- [grammar-w600-h315.og.generated.webp](#file-social-share-cards-generated-grammar-w600-h315-og-generated-webp)
- [grammar-w600-h338.x.generated.gif](#file-social-share-cards-generated-grammar-w600-h338-x-generated-gif)
- [grammar-w600-h338.x.generated.mp4](#file-social-share-cards-generated-grammar-w600-h338-x-generated-mp4)
- [grammar-w600-h338.x.generated.png](#file-social-share-cards-generated-grammar-w600-h338-x-generated-png)
- [grammar-w600-h338.x.generated.webp](#file-social-share-cards-generated-grammar-w600-h338-x-generated-webp)
- [grammar-w810-h810.square.generated.gif](#file-social-share-cards-generated-grammar-w810-h810-square-generated-gif)
- [grammar-w810-h810.square.generated.mp4](#file-social-share-cards-generated-grammar-w810-h810-square-generated-mp4)
- [grammar-w810-h810.square.generated.png](#file-social-share-cards-generated-grammar-w810-h810-square-generated-png)
- [grammar-w810-h810.square.generated.webp](#file-social-share-cards-generated-grammar-w810-h810-square-generated-webp)
- [grammar-w900-h472.og.generated.mp4](#file-social-share-cards-generated-grammar-w900-h472-og-generated-mp4)
- [grammar-w900-h473.og.generated.gif](#file-social-share-cards-generated-grammar-w900-h473-og-generated-gif)
- [grammar-w900-h473.og.generated.png](#file-social-share-cards-generated-grammar-w900-h473-og-generated-png)
- [grammar-w900-h473.og.generated.webp](#file-social-share-cards-generated-grammar-w900-h473-og-generated-webp)
- [grammar-w900-h506.x.generated.gif](#file-social-share-cards-generated-grammar-w900-h506-x-generated-gif)
- [grammar-w900-h506.x.generated.mp4](#file-social-share-cards-generated-grammar-w900-h506-x-generated-mp4)
- [grammar-w900-h506.x.generated.png](#file-social-share-cards-generated-grammar-w900-h506-x-generated-png)
- [grammar-w900-h506.x.generated.webp](#file-social-share-cards-generated-grammar-w900-h506-x-generated-webp)
- [home-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-home-w1080-h1080-square-generated-gif)
- [home-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-home-w1080-h1080-square-generated-mp4)
- [home-w1080-h1080.square.generated.png](#file-social-share-cards-generated-home-w1080-h1080-square-generated-png)
- [home-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-home-w1080-h1080-square-generated-webp)
- [home-w1200-h630.og.generated.gif](#file-social-share-cards-generated-home-w1200-h630-og-generated-gif)
- [home-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-home-w1200-h630-og-generated-mp4)
- [home-w1200-h630.og.generated.png](#file-social-share-cards-generated-home-w1200-h630-og-generated-png)
- [home-w1200-h630.og.generated.webp](#file-social-share-cards-generated-home-w1200-h630-og-generated-webp)
- [home-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-home-w1200-h674-x-generated-mp4)
- [home-w1200-h675.x.generated.gif](#file-social-share-cards-generated-home-w1200-h675-x-generated-gif)
- [home-w1200-h675.x.generated.png](#file-social-share-cards-generated-home-w1200-h675-x-generated-png)
- [home-w1200-h675.x.generated.webp](#file-social-share-cards-generated-home-w1200-h675-x-generated-webp)
- [home-w270-h270.square.generated.gif](#file-social-share-cards-generated-home-w270-h270-square-generated-gif)
- [home-w270-h270.square.generated.mp4](#file-social-share-cards-generated-home-w270-h270-square-generated-mp4)
- [home-w270-h270.square.generated.png](#file-social-share-cards-generated-home-w270-h270-square-generated-png)
- [home-w270-h270.square.generated.webp](#file-social-share-cards-generated-home-w270-h270-square-generated-webp)
- [home-w300-h158.og.generated.gif](#file-social-share-cards-generated-home-w300-h158-og-generated-gif)
- [home-w300-h158.og.generated.mp4](#file-social-share-cards-generated-home-w300-h158-og-generated-mp4)
- [home-w300-h158.og.generated.png](#file-social-share-cards-generated-home-w300-h158-og-generated-png)
- [home-w300-h158.og.generated.webp](#file-social-share-cards-generated-home-w300-h158-og-generated-webp)
- [home-w300-h168.x.generated.mp4](#file-social-share-cards-generated-home-w300-h168-x-generated-mp4)
- [home-w300-h169.x.generated.gif](#file-social-share-cards-generated-home-w300-h169-x-generated-gif)
- [home-w300-h169.x.generated.png](#file-social-share-cards-generated-home-w300-h169-x-generated-png)
- [home-w300-h169.x.generated.webp](#file-social-share-cards-generated-home-w300-h169-x-generated-webp)
- [home-w540-h540.square.generated.gif](#file-social-share-cards-generated-home-w540-h540-square-generated-gif)
- [home-w540-h540.square.generated.mp4](#file-social-share-cards-generated-home-w540-h540-square-generated-mp4)
- [home-w540-h540.square.generated.png](#file-social-share-cards-generated-home-w540-h540-square-generated-png)
- [home-w540-h540.square.generated.webp](#file-social-share-cards-generated-home-w540-h540-square-generated-webp)
- [home-w600-h314.og.generated.mp4](#file-social-share-cards-generated-home-w600-h314-og-generated-mp4)
- [home-w600-h315.og.generated.gif](#file-social-share-cards-generated-home-w600-h315-og-generated-gif)
- [home-w600-h315.og.generated.png](#file-social-share-cards-generated-home-w600-h315-og-generated-png)
- [home-w600-h315.og.generated.webp](#file-social-share-cards-generated-home-w600-h315-og-generated-webp)
- [home-w600-h338.x.generated.gif](#file-social-share-cards-generated-home-w600-h338-x-generated-gif)
- [home-w600-h338.x.generated.mp4](#file-social-share-cards-generated-home-w600-h338-x-generated-mp4)
- [home-w600-h338.x.generated.png](#file-social-share-cards-generated-home-w600-h338-x-generated-png)
- [home-w600-h338.x.generated.webp](#file-social-share-cards-generated-home-w600-h338-x-generated-webp)
- [home-w810-h810.square.generated.gif](#file-social-share-cards-generated-home-w810-h810-square-generated-gif)
- [home-w810-h810.square.generated.mp4](#file-social-share-cards-generated-home-w810-h810-square-generated-mp4)
- [home-w810-h810.square.generated.png](#file-social-share-cards-generated-home-w810-h810-square-generated-png)
- [home-w810-h810.square.generated.webp](#file-social-share-cards-generated-home-w810-h810-square-generated-webp)
- [home-w900-h472.og.generated.mp4](#file-social-share-cards-generated-home-w900-h472-og-generated-mp4)
- [home-w900-h473.og.generated.gif](#file-social-share-cards-generated-home-w900-h473-og-generated-gif)
- [home-w900-h473.og.generated.png](#file-social-share-cards-generated-home-w900-h473-og-generated-png)
- [home-w900-h473.og.generated.webp](#file-social-share-cards-generated-home-w900-h473-og-generated-webp)
- [home-w900-h506.x.generated.gif](#file-social-share-cards-generated-home-w900-h506-x-generated-gif)
- [home-w900-h506.x.generated.mp4](#file-social-share-cards-generated-home-w900-h506-x-generated-mp4)
- [home-w900-h506.x.generated.png](#file-social-share-cards-generated-home-w900-h506-x-generated-png)
- [home-w900-h506.x.generated.webp](#file-social-share-cards-generated-home-w900-h506-x-generated-webp)
- [information-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-information-w1080-h1080-square-generated-gif)
- [information-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-information-w1080-h1080-square-generated-mp4)
- [information-w1080-h1080.square.generated.png](#file-social-share-cards-generated-information-w1080-h1080-square-generated-png)
- [information-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-information-w1080-h1080-square-generated-webp)
- [information-w1200-h630.og.generated.gif](#file-social-share-cards-generated-information-w1200-h630-og-generated-gif)
- [information-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-information-w1200-h630-og-generated-mp4)
- [information-w1200-h630.og.generated.png](#file-social-share-cards-generated-information-w1200-h630-og-generated-png)
- [information-w1200-h630.og.generated.webp](#file-social-share-cards-generated-information-w1200-h630-og-generated-webp)
- [information-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-information-w1200-h674-x-generated-mp4)
- [information-w1200-h675.x.generated.gif](#file-social-share-cards-generated-information-w1200-h675-x-generated-gif)
- [information-w1200-h675.x.generated.png](#file-social-share-cards-generated-information-w1200-h675-x-generated-png)
- [information-w1200-h675.x.generated.webp](#file-social-share-cards-generated-information-w1200-h675-x-generated-webp)
- [information-w270-h270.square.generated.gif](#file-social-share-cards-generated-information-w270-h270-square-generated-gif)
- [information-w270-h270.square.generated.mp4](#file-social-share-cards-generated-information-w270-h270-square-generated-mp4)
- [information-w270-h270.square.generated.png](#file-social-share-cards-generated-information-w270-h270-square-generated-png)
- [information-w270-h270.square.generated.webp](#file-social-share-cards-generated-information-w270-h270-square-generated-webp)
- [information-w300-h158.og.generated.gif](#file-social-share-cards-generated-information-w300-h158-og-generated-gif)
- [information-w300-h158.og.generated.mp4](#file-social-share-cards-generated-information-w300-h158-og-generated-mp4)
- [information-w300-h158.og.generated.png](#file-social-share-cards-generated-information-w300-h158-og-generated-png)
- [information-w300-h158.og.generated.webp](#file-social-share-cards-generated-information-w300-h158-og-generated-webp)
- [information-w300-h168.x.generated.mp4](#file-social-share-cards-generated-information-w300-h168-x-generated-mp4)
- [information-w300-h169.x.generated.gif](#file-social-share-cards-generated-information-w300-h169-x-generated-gif)
- [information-w300-h169.x.generated.png](#file-social-share-cards-generated-information-w300-h169-x-generated-png)
- [information-w300-h169.x.generated.webp](#file-social-share-cards-generated-information-w300-h169-x-generated-webp)
- [information-w540-h540.square.generated.gif](#file-social-share-cards-generated-information-w540-h540-square-generated-gif)
- [information-w540-h540.square.generated.mp4](#file-social-share-cards-generated-information-w540-h540-square-generated-mp4)
- [information-w540-h540.square.generated.png](#file-social-share-cards-generated-information-w540-h540-square-generated-png)
- [information-w540-h540.square.generated.webp](#file-social-share-cards-generated-information-w540-h540-square-generated-webp)
- [information-w600-h314.og.generated.mp4](#file-social-share-cards-generated-information-w600-h314-og-generated-mp4)
- [information-w600-h315.og.generated.gif](#file-social-share-cards-generated-information-w600-h315-og-generated-gif)
- [information-w600-h315.og.generated.png](#file-social-share-cards-generated-information-w600-h315-og-generated-png)
- [information-w600-h315.og.generated.webp](#file-social-share-cards-generated-information-w600-h315-og-generated-webp)
- [information-w600-h338.x.generated.gif](#file-social-share-cards-generated-information-w600-h338-x-generated-gif)
- [information-w600-h338.x.generated.mp4](#file-social-share-cards-generated-information-w600-h338-x-generated-mp4)
- [information-w600-h338.x.generated.png](#file-social-share-cards-generated-information-w600-h338-x-generated-png)
- [information-w600-h338.x.generated.webp](#file-social-share-cards-generated-information-w600-h338-x-generated-webp)
- [information-w810-h810.square.generated.gif](#file-social-share-cards-generated-information-w810-h810-square-generated-gif)
- [information-w810-h810.square.generated.mp4](#file-social-share-cards-generated-information-w810-h810-square-generated-mp4)
- [information-w810-h810.square.generated.png](#file-social-share-cards-generated-information-w810-h810-square-generated-png)
- [information-w810-h810.square.generated.webp](#file-social-share-cards-generated-information-w810-h810-square-generated-webp)
- [information-w900-h472.og.generated.mp4](#file-social-share-cards-generated-information-w900-h472-og-generated-mp4)
- [information-w900-h473.og.generated.gif](#file-social-share-cards-generated-information-w900-h473-og-generated-gif)
- [information-w900-h473.og.generated.png](#file-social-share-cards-generated-information-w900-h473-og-generated-png)
- [information-w900-h473.og.generated.webp](#file-social-share-cards-generated-information-w900-h473-og-generated-webp)
- [information-w900-h506.x.generated.gif](#file-social-share-cards-generated-information-w900-h506-x-generated-gif)
- [information-w900-h506.x.generated.mp4](#file-social-share-cards-generated-information-w900-h506-x-generated-mp4)
- [information-w900-h506.x.generated.png](#file-social-share-cards-generated-information-w900-h506-x-generated-png)
- [information-w900-h506.x.generated.webp](#file-social-share-cards-generated-information-w900-h506-x-generated-webp)
- [license-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-license-w1080-h1080-square-generated-gif)
- [license-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-license-w1080-h1080-square-generated-mp4)
- [license-w1080-h1080.square.generated.png](#file-social-share-cards-generated-license-w1080-h1080-square-generated-png)
- [license-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-license-w1080-h1080-square-generated-webp)
- [license-w1200-h630.og.generated.gif](#file-social-share-cards-generated-license-w1200-h630-og-generated-gif)
- [license-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-license-w1200-h630-og-generated-mp4)
- [license-w1200-h630.og.generated.png](#file-social-share-cards-generated-license-w1200-h630-og-generated-png)
- [license-w1200-h630.og.generated.webp](#file-social-share-cards-generated-license-w1200-h630-og-generated-webp)
- [license-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-license-w1200-h674-x-generated-mp4)
- [license-w1200-h675.x.generated.gif](#file-social-share-cards-generated-license-w1200-h675-x-generated-gif)
- [license-w1200-h675.x.generated.png](#file-social-share-cards-generated-license-w1200-h675-x-generated-png)
- [license-w1200-h675.x.generated.webp](#file-social-share-cards-generated-license-w1200-h675-x-generated-webp)
- [license-w270-h270.square.generated.gif](#file-social-share-cards-generated-license-w270-h270-square-generated-gif)
- [license-w270-h270.square.generated.mp4](#file-social-share-cards-generated-license-w270-h270-square-generated-mp4)
- [license-w270-h270.square.generated.png](#file-social-share-cards-generated-license-w270-h270-square-generated-png)
- [license-w270-h270.square.generated.webp](#file-social-share-cards-generated-license-w270-h270-square-generated-webp)
- [license-w300-h158.og.generated.gif](#file-social-share-cards-generated-license-w300-h158-og-generated-gif)
- [license-w300-h158.og.generated.mp4](#file-social-share-cards-generated-license-w300-h158-og-generated-mp4)
- [license-w300-h158.og.generated.png](#file-social-share-cards-generated-license-w300-h158-og-generated-png)
- [license-w300-h158.og.generated.webp](#file-social-share-cards-generated-license-w300-h158-og-generated-webp)
- [license-w300-h168.x.generated.mp4](#file-social-share-cards-generated-license-w300-h168-x-generated-mp4)
- [license-w300-h169.x.generated.gif](#file-social-share-cards-generated-license-w300-h169-x-generated-gif)
- [license-w300-h169.x.generated.png](#file-social-share-cards-generated-license-w300-h169-x-generated-png)
- [license-w300-h169.x.generated.webp](#file-social-share-cards-generated-license-w300-h169-x-generated-webp)
- [license-w540-h540.square.generated.gif](#file-social-share-cards-generated-license-w540-h540-square-generated-gif)
- [license-w540-h540.square.generated.mp4](#file-social-share-cards-generated-license-w540-h540-square-generated-mp4)
- [license-w540-h540.square.generated.png](#file-social-share-cards-generated-license-w540-h540-square-generated-png)
- [license-w540-h540.square.generated.webp](#file-social-share-cards-generated-license-w540-h540-square-generated-webp)
- [license-w600-h314.og.generated.mp4](#file-social-share-cards-generated-license-w600-h314-og-generated-mp4)
- [license-w600-h315.og.generated.gif](#file-social-share-cards-generated-license-w600-h315-og-generated-gif)
- [license-w600-h315.og.generated.png](#file-social-share-cards-generated-license-w600-h315-og-generated-png)
- [license-w600-h315.og.generated.webp](#file-social-share-cards-generated-license-w600-h315-og-generated-webp)
- [license-w600-h338.x.generated.gif](#file-social-share-cards-generated-license-w600-h338-x-generated-gif)
- [license-w600-h338.x.generated.mp4](#file-social-share-cards-generated-license-w600-h338-x-generated-mp4)
- [license-w600-h338.x.generated.png](#file-social-share-cards-generated-license-w600-h338-x-generated-png)
- [license-w600-h338.x.generated.webp](#file-social-share-cards-generated-license-w600-h338-x-generated-webp)
- [license-w810-h810.square.generated.gif](#file-social-share-cards-generated-license-w810-h810-square-generated-gif)
- [license-w810-h810.square.generated.mp4](#file-social-share-cards-generated-license-w810-h810-square-generated-mp4)
- [license-w810-h810.square.generated.png](#file-social-share-cards-generated-license-w810-h810-square-generated-png)
- [license-w810-h810.square.generated.webp](#file-social-share-cards-generated-license-w810-h810-square-generated-webp)
- [license-w900-h472.og.generated.mp4](#file-social-share-cards-generated-license-w900-h472-og-generated-mp4)
- [license-w900-h473.og.generated.gif](#file-social-share-cards-generated-license-w900-h473-og-generated-gif)
- [license-w900-h473.og.generated.png](#file-social-share-cards-generated-license-w900-h473-og-generated-png)
- [license-w900-h473.og.generated.webp](#file-social-share-cards-generated-license-w900-h473-og-generated-webp)
- [license-w900-h506.x.generated.gif](#file-social-share-cards-generated-license-w900-h506-x-generated-gif)
- [license-w900-h506.x.generated.mp4](#file-social-share-cards-generated-license-w900-h506-x-generated-mp4)
- [license-w900-h506.x.generated.png](#file-social-share-cards-generated-license-w900-h506-x-generated-png)
- [license-w900-h506.x.generated.webp](#file-social-share-cards-generated-license-w900-h506-x-generated-webp)
- [methodology-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-methodology-w1080-h1080-square-generated-gif)
- [methodology-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-methodology-w1080-h1080-square-generated-mp4)
- [methodology-w1080-h1080.square.generated.png](#file-social-share-cards-generated-methodology-w1080-h1080-square-generated-png)
- [methodology-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-methodology-w1080-h1080-square-generated-webp)
- [methodology-w1200-h630.og.generated.gif](#file-social-share-cards-generated-methodology-w1200-h630-og-generated-gif)
- [methodology-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-methodology-w1200-h630-og-generated-mp4)
- [methodology-w1200-h630.og.generated.png](#file-social-share-cards-generated-methodology-w1200-h630-og-generated-png)
- [methodology-w1200-h630.og.generated.webp](#file-social-share-cards-generated-methodology-w1200-h630-og-generated-webp)
- [methodology-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-methodology-w1200-h674-x-generated-mp4)
- [methodology-w1200-h675.x.generated.gif](#file-social-share-cards-generated-methodology-w1200-h675-x-generated-gif)
- [methodology-w1200-h675.x.generated.png](#file-social-share-cards-generated-methodology-w1200-h675-x-generated-png)
- [methodology-w1200-h675.x.generated.webp](#file-social-share-cards-generated-methodology-w1200-h675-x-generated-webp)
- [methodology-w270-h270.square.generated.gif](#file-social-share-cards-generated-methodology-w270-h270-square-generated-gif)
- [methodology-w270-h270.square.generated.mp4](#file-social-share-cards-generated-methodology-w270-h270-square-generated-mp4)
- [methodology-w270-h270.square.generated.png](#file-social-share-cards-generated-methodology-w270-h270-square-generated-png)
- [methodology-w270-h270.square.generated.webp](#file-social-share-cards-generated-methodology-w270-h270-square-generated-webp)
- [methodology-w300-h158.og.generated.gif](#file-social-share-cards-generated-methodology-w300-h158-og-generated-gif)
- [methodology-w300-h158.og.generated.mp4](#file-social-share-cards-generated-methodology-w300-h158-og-generated-mp4)
- [methodology-w300-h158.og.generated.png](#file-social-share-cards-generated-methodology-w300-h158-og-generated-png)
- [methodology-w300-h158.og.generated.webp](#file-social-share-cards-generated-methodology-w300-h158-og-generated-webp)
- [methodology-w300-h168.x.generated.mp4](#file-social-share-cards-generated-methodology-w300-h168-x-generated-mp4)
- [methodology-w300-h169.x.generated.gif](#file-social-share-cards-generated-methodology-w300-h169-x-generated-gif)
- [methodology-w300-h169.x.generated.png](#file-social-share-cards-generated-methodology-w300-h169-x-generated-png)
- [methodology-w300-h169.x.generated.webp](#file-social-share-cards-generated-methodology-w300-h169-x-generated-webp)
- [methodology-w540-h540.square.generated.gif](#file-social-share-cards-generated-methodology-w540-h540-square-generated-gif)
- [methodology-w540-h540.square.generated.mp4](#file-social-share-cards-generated-methodology-w540-h540-square-generated-mp4)
- [methodology-w540-h540.square.generated.png](#file-social-share-cards-generated-methodology-w540-h540-square-generated-png)
- [methodology-w540-h540.square.generated.webp](#file-social-share-cards-generated-methodology-w540-h540-square-generated-webp)
- [methodology-w600-h314.og.generated.mp4](#file-social-share-cards-generated-methodology-w600-h314-og-generated-mp4)
- [methodology-w600-h315.og.generated.gif](#file-social-share-cards-generated-methodology-w600-h315-og-generated-gif)
- [methodology-w600-h315.og.generated.png](#file-social-share-cards-generated-methodology-w600-h315-og-generated-png)
- [methodology-w600-h315.og.generated.webp](#file-social-share-cards-generated-methodology-w600-h315-og-generated-webp)
- [methodology-w600-h338.x.generated.gif](#file-social-share-cards-generated-methodology-w600-h338-x-generated-gif)
- [methodology-w600-h338.x.generated.mp4](#file-social-share-cards-generated-methodology-w600-h338-x-generated-mp4)
- [methodology-w600-h338.x.generated.png](#file-social-share-cards-generated-methodology-w600-h338-x-generated-png)
- [methodology-w600-h338.x.generated.webp](#file-social-share-cards-generated-methodology-w600-h338-x-generated-webp)
- [methodology-w810-h810.square.generated.gif](#file-social-share-cards-generated-methodology-w810-h810-square-generated-gif)
- [methodology-w810-h810.square.generated.mp4](#file-social-share-cards-generated-methodology-w810-h810-square-generated-mp4)
- [methodology-w810-h810.square.generated.png](#file-social-share-cards-generated-methodology-w810-h810-square-generated-png)
- [methodology-w810-h810.square.generated.webp](#file-social-share-cards-generated-methodology-w810-h810-square-generated-webp)
- [methodology-w900-h472.og.generated.mp4](#file-social-share-cards-generated-methodology-w900-h472-og-generated-mp4)
- [methodology-w900-h473.og.generated.gif](#file-social-share-cards-generated-methodology-w900-h473-og-generated-gif)
- [methodology-w900-h473.og.generated.png](#file-social-share-cards-generated-methodology-w900-h473-og-generated-png)
- [methodology-w900-h473.og.generated.webp](#file-social-share-cards-generated-methodology-w900-h473-og-generated-webp)
- [methodology-w900-h506.x.generated.gif](#file-social-share-cards-generated-methodology-w900-h506-x-generated-gif)
- [methodology-w900-h506.x.generated.mp4](#file-social-share-cards-generated-methodology-w900-h506-x-generated-mp4)
- [methodology-w900-h506.x.generated.png](#file-social-share-cards-generated-methodology-w900-h506-x-generated-png)
- [methodology-w900-h506.x.generated.webp](#file-social-share-cards-generated-methodology-w900-h506-x-generated-webp)
- [ontology-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-ontology-w1080-h1080-square-generated-gif)
- [ontology-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-ontology-w1080-h1080-square-generated-mp4)
- [ontology-w1080-h1080.square.generated.png](#file-social-share-cards-generated-ontology-w1080-h1080-square-generated-png)
- [ontology-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-ontology-w1080-h1080-square-generated-webp)
- [ontology-w1200-h630.og.generated.gif](#file-social-share-cards-generated-ontology-w1200-h630-og-generated-gif)
- [ontology-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-ontology-w1200-h630-og-generated-mp4)
- [ontology-w1200-h630.og.generated.png](#file-social-share-cards-generated-ontology-w1200-h630-og-generated-png)
- [ontology-w1200-h630.og.generated.webp](#file-social-share-cards-generated-ontology-w1200-h630-og-generated-webp)
- [ontology-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-ontology-w1200-h674-x-generated-mp4)
- [ontology-w1200-h675.x.generated.gif](#file-social-share-cards-generated-ontology-w1200-h675-x-generated-gif)
- [ontology-w1200-h675.x.generated.png](#file-social-share-cards-generated-ontology-w1200-h675-x-generated-png)
- [ontology-w1200-h675.x.generated.webp](#file-social-share-cards-generated-ontology-w1200-h675-x-generated-webp)
- [ontology-w270-h270.square.generated.gif](#file-social-share-cards-generated-ontology-w270-h270-square-generated-gif)
- [ontology-w270-h270.square.generated.mp4](#file-social-share-cards-generated-ontology-w270-h270-square-generated-mp4)
- [ontology-w270-h270.square.generated.png](#file-social-share-cards-generated-ontology-w270-h270-square-generated-png)
- [ontology-w270-h270.square.generated.webp](#file-social-share-cards-generated-ontology-w270-h270-square-generated-webp)
- [ontology-w300-h158.og.generated.gif](#file-social-share-cards-generated-ontology-w300-h158-og-generated-gif)
- [ontology-w300-h158.og.generated.mp4](#file-social-share-cards-generated-ontology-w300-h158-og-generated-mp4)
- [ontology-w300-h158.og.generated.png](#file-social-share-cards-generated-ontology-w300-h158-og-generated-png)
- [ontology-w300-h158.og.generated.webp](#file-social-share-cards-generated-ontology-w300-h158-og-generated-webp)
- [ontology-w300-h168.x.generated.mp4](#file-social-share-cards-generated-ontology-w300-h168-x-generated-mp4)
- [ontology-w300-h169.x.generated.gif](#file-social-share-cards-generated-ontology-w300-h169-x-generated-gif)
- [ontology-w300-h169.x.generated.png](#file-social-share-cards-generated-ontology-w300-h169-x-generated-png)
- [ontology-w300-h169.x.generated.webp](#file-social-share-cards-generated-ontology-w300-h169-x-generated-webp)
- [ontology-w540-h540.square.generated.gif](#file-social-share-cards-generated-ontology-w540-h540-square-generated-gif)
- [ontology-w540-h540.square.generated.mp4](#file-social-share-cards-generated-ontology-w540-h540-square-generated-mp4)
- [ontology-w540-h540.square.generated.png](#file-social-share-cards-generated-ontology-w540-h540-square-generated-png)
- [ontology-w540-h540.square.generated.webp](#file-social-share-cards-generated-ontology-w540-h540-square-generated-webp)
- [ontology-w600-h314.og.generated.mp4](#file-social-share-cards-generated-ontology-w600-h314-og-generated-mp4)
- [ontology-w600-h315.og.generated.gif](#file-social-share-cards-generated-ontology-w600-h315-og-generated-gif)
- [ontology-w600-h315.og.generated.png](#file-social-share-cards-generated-ontology-w600-h315-og-generated-png)
- [ontology-w600-h315.og.generated.webp](#file-social-share-cards-generated-ontology-w600-h315-og-generated-webp)
- [ontology-w600-h338.x.generated.gif](#file-social-share-cards-generated-ontology-w600-h338-x-generated-gif)
- [ontology-w600-h338.x.generated.mp4](#file-social-share-cards-generated-ontology-w600-h338-x-generated-mp4)
- [ontology-w600-h338.x.generated.png](#file-social-share-cards-generated-ontology-w600-h338-x-generated-png)
- [ontology-w600-h338.x.generated.webp](#file-social-share-cards-generated-ontology-w600-h338-x-generated-webp)
- [ontology-w810-h810.square.generated.gif](#file-social-share-cards-generated-ontology-w810-h810-square-generated-gif)
- [ontology-w810-h810.square.generated.mp4](#file-social-share-cards-generated-ontology-w810-h810-square-generated-mp4)
- [ontology-w810-h810.square.generated.png](#file-social-share-cards-generated-ontology-w810-h810-square-generated-png)
- [ontology-w810-h810.square.generated.webp](#file-social-share-cards-generated-ontology-w810-h810-square-generated-webp)
- [ontology-w900-h472.og.generated.mp4](#file-social-share-cards-generated-ontology-w900-h472-og-generated-mp4)
- [ontology-w900-h473.og.generated.gif](#file-social-share-cards-generated-ontology-w900-h473-og-generated-gif)
- [ontology-w900-h473.og.generated.png](#file-social-share-cards-generated-ontology-w900-h473-og-generated-png)
- [ontology-w900-h473.og.generated.webp](#file-social-share-cards-generated-ontology-w900-h473-og-generated-webp)
- [ontology-w900-h506.x.generated.gif](#file-social-share-cards-generated-ontology-w900-h506-x-generated-gif)
- [ontology-w900-h506.x.generated.mp4](#file-social-share-cards-generated-ontology-w900-h506-x-generated-mp4)
- [ontology-w900-h506.x.generated.png](#file-social-share-cards-generated-ontology-w900-h506-x-generated-png)
- [ontology-w900-h506.x.generated.webp](#file-social-share-cards-generated-ontology-w900-h506-x-generated-webp)
- [privacy-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-privacy-w1080-h1080-square-generated-gif)
- [privacy-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-privacy-w1080-h1080-square-generated-mp4)
- [privacy-w1080-h1080.square.generated.png](#file-social-share-cards-generated-privacy-w1080-h1080-square-generated-png)
- [privacy-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-privacy-w1080-h1080-square-generated-webp)
- [privacy-w1200-h630.og.generated.gif](#file-social-share-cards-generated-privacy-w1200-h630-og-generated-gif)
- [privacy-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-privacy-w1200-h630-og-generated-mp4)
- [privacy-w1200-h630.og.generated.png](#file-social-share-cards-generated-privacy-w1200-h630-og-generated-png)
- [privacy-w1200-h630.og.generated.webp](#file-social-share-cards-generated-privacy-w1200-h630-og-generated-webp)
- [privacy-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-privacy-w1200-h674-x-generated-mp4)
- [privacy-w1200-h675.x.generated.gif](#file-social-share-cards-generated-privacy-w1200-h675-x-generated-gif)
- [privacy-w1200-h675.x.generated.png](#file-social-share-cards-generated-privacy-w1200-h675-x-generated-png)
- [privacy-w1200-h675.x.generated.webp](#file-social-share-cards-generated-privacy-w1200-h675-x-generated-webp)
- [privacy-w270-h270.square.generated.gif](#file-social-share-cards-generated-privacy-w270-h270-square-generated-gif)
- [privacy-w270-h270.square.generated.mp4](#file-social-share-cards-generated-privacy-w270-h270-square-generated-mp4)
- [privacy-w270-h270.square.generated.png](#file-social-share-cards-generated-privacy-w270-h270-square-generated-png)
- [privacy-w270-h270.square.generated.webp](#file-social-share-cards-generated-privacy-w270-h270-square-generated-webp)
- [privacy-w300-h158.og.generated.gif](#file-social-share-cards-generated-privacy-w300-h158-og-generated-gif)
- [privacy-w300-h158.og.generated.mp4](#file-social-share-cards-generated-privacy-w300-h158-og-generated-mp4)
- [privacy-w300-h158.og.generated.png](#file-social-share-cards-generated-privacy-w300-h158-og-generated-png)
- [privacy-w300-h158.og.generated.webp](#file-social-share-cards-generated-privacy-w300-h158-og-generated-webp)
- [privacy-w300-h168.x.generated.mp4](#file-social-share-cards-generated-privacy-w300-h168-x-generated-mp4)
- [privacy-w300-h169.x.generated.gif](#file-social-share-cards-generated-privacy-w300-h169-x-generated-gif)
- [privacy-w300-h169.x.generated.png](#file-social-share-cards-generated-privacy-w300-h169-x-generated-png)
- [privacy-w300-h169.x.generated.webp](#file-social-share-cards-generated-privacy-w300-h169-x-generated-webp)
- [privacy-w540-h540.square.generated.gif](#file-social-share-cards-generated-privacy-w540-h540-square-generated-gif)
- [privacy-w540-h540.square.generated.mp4](#file-social-share-cards-generated-privacy-w540-h540-square-generated-mp4)
- [privacy-w540-h540.square.generated.png](#file-social-share-cards-generated-privacy-w540-h540-square-generated-png)
- [privacy-w540-h540.square.generated.webp](#file-social-share-cards-generated-privacy-w540-h540-square-generated-webp)
- [privacy-w600-h314.og.generated.mp4](#file-social-share-cards-generated-privacy-w600-h314-og-generated-mp4)
- [privacy-w600-h315.og.generated.gif](#file-social-share-cards-generated-privacy-w600-h315-og-generated-gif)
- [privacy-w600-h315.og.generated.png](#file-social-share-cards-generated-privacy-w600-h315-og-generated-png)
- [privacy-w600-h315.og.generated.webp](#file-social-share-cards-generated-privacy-w600-h315-og-generated-webp)
- [privacy-w600-h338.x.generated.gif](#file-social-share-cards-generated-privacy-w600-h338-x-generated-gif)
- [privacy-w600-h338.x.generated.mp4](#file-social-share-cards-generated-privacy-w600-h338-x-generated-mp4)
- [privacy-w600-h338.x.generated.png](#file-social-share-cards-generated-privacy-w600-h338-x-generated-png)
- [privacy-w600-h338.x.generated.webp](#file-social-share-cards-generated-privacy-w600-h338-x-generated-webp)
- [privacy-w810-h810.square.generated.gif](#file-social-share-cards-generated-privacy-w810-h810-square-generated-gif)
- [privacy-w810-h810.square.generated.mp4](#file-social-share-cards-generated-privacy-w810-h810-square-generated-mp4)
- [privacy-w810-h810.square.generated.png](#file-social-share-cards-generated-privacy-w810-h810-square-generated-png)
- [privacy-w810-h810.square.generated.webp](#file-social-share-cards-generated-privacy-w810-h810-square-generated-webp)
- [privacy-w900-h472.og.generated.mp4](#file-social-share-cards-generated-privacy-w900-h472-og-generated-mp4)
- [privacy-w900-h473.og.generated.gif](#file-social-share-cards-generated-privacy-w900-h473-og-generated-gif)
- [privacy-w900-h473.og.generated.png](#file-social-share-cards-generated-privacy-w900-h473-og-generated-png)
- [privacy-w900-h473.og.generated.webp](#file-social-share-cards-generated-privacy-w900-h473-og-generated-webp)
- [privacy-w900-h506.x.generated.gif](#file-social-share-cards-generated-privacy-w900-h506-x-generated-gif)
- [privacy-w900-h506.x.generated.mp4](#file-social-share-cards-generated-privacy-w900-h506-x-generated-mp4)
- [privacy-w900-h506.x.generated.png](#file-social-share-cards-generated-privacy-w900-h506-x-generated-png)
- [privacy-w900-h506.x.generated.webp](#file-social-share-cards-generated-privacy-w900-h506-x-generated-webp)
- [search-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-search-w1080-h1080-square-generated-gif)
- [search-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-search-w1080-h1080-square-generated-mp4)
- [search-w1080-h1080.square.generated.png](#file-social-share-cards-generated-search-w1080-h1080-square-generated-png)
- [search-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-search-w1080-h1080-square-generated-webp)
- [search-w1200-h630.og.generated.gif](#file-social-share-cards-generated-search-w1200-h630-og-generated-gif)
- [search-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-search-w1200-h630-og-generated-mp4)
- [search-w1200-h630.og.generated.png](#file-social-share-cards-generated-search-w1200-h630-og-generated-png)
- [search-w1200-h630.og.generated.webp](#file-social-share-cards-generated-search-w1200-h630-og-generated-webp)
- [search-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-search-w1200-h674-x-generated-mp4)
- [search-w1200-h675.x.generated.gif](#file-social-share-cards-generated-search-w1200-h675-x-generated-gif)
- [search-w1200-h675.x.generated.png](#file-social-share-cards-generated-search-w1200-h675-x-generated-png)
- [search-w1200-h675.x.generated.webp](#file-social-share-cards-generated-search-w1200-h675-x-generated-webp)
- [search-w270-h270.square.generated.gif](#file-social-share-cards-generated-search-w270-h270-square-generated-gif)
- [search-w270-h270.square.generated.mp4](#file-social-share-cards-generated-search-w270-h270-square-generated-mp4)
- [search-w270-h270.square.generated.png](#file-social-share-cards-generated-search-w270-h270-square-generated-png)
- [search-w270-h270.square.generated.webp](#file-social-share-cards-generated-search-w270-h270-square-generated-webp)
- [search-w300-h158.og.generated.gif](#file-social-share-cards-generated-search-w300-h158-og-generated-gif)
- [search-w300-h158.og.generated.mp4](#file-social-share-cards-generated-search-w300-h158-og-generated-mp4)
- [search-w300-h158.og.generated.png](#file-social-share-cards-generated-search-w300-h158-og-generated-png)
- [search-w300-h158.og.generated.webp](#file-social-share-cards-generated-search-w300-h158-og-generated-webp)
- [search-w300-h168.x.generated.mp4](#file-social-share-cards-generated-search-w300-h168-x-generated-mp4)
- [search-w300-h169.x.generated.gif](#file-social-share-cards-generated-search-w300-h169-x-generated-gif)
- [search-w300-h169.x.generated.png](#file-social-share-cards-generated-search-w300-h169-x-generated-png)
- [search-w300-h169.x.generated.webp](#file-social-share-cards-generated-search-w300-h169-x-generated-webp)
- [search-w540-h540.square.generated.gif](#file-social-share-cards-generated-search-w540-h540-square-generated-gif)
- [search-w540-h540.square.generated.mp4](#file-social-share-cards-generated-search-w540-h540-square-generated-mp4)
- [search-w540-h540.square.generated.png](#file-social-share-cards-generated-search-w540-h540-square-generated-png)
- [search-w540-h540.square.generated.webp](#file-social-share-cards-generated-search-w540-h540-square-generated-webp)
- [search-w600-h314.og.generated.mp4](#file-social-share-cards-generated-search-w600-h314-og-generated-mp4)
- [search-w600-h315.og.generated.gif](#file-social-share-cards-generated-search-w600-h315-og-generated-gif)
- [search-w600-h315.og.generated.png](#file-social-share-cards-generated-search-w600-h315-og-generated-png)
- [search-w600-h315.og.generated.webp](#file-social-share-cards-generated-search-w600-h315-og-generated-webp)
- [search-w600-h338.x.generated.gif](#file-social-share-cards-generated-search-w600-h338-x-generated-gif)
- [search-w600-h338.x.generated.mp4](#file-social-share-cards-generated-search-w600-h338-x-generated-mp4)
- [search-w600-h338.x.generated.png](#file-social-share-cards-generated-search-w600-h338-x-generated-png)
- [search-w600-h338.x.generated.webp](#file-social-share-cards-generated-search-w600-h338-x-generated-webp)
- [search-w810-h810.square.generated.gif](#file-social-share-cards-generated-search-w810-h810-square-generated-gif)
- [search-w810-h810.square.generated.mp4](#file-social-share-cards-generated-search-w810-h810-square-generated-mp4)
- [search-w810-h810.square.generated.png](#file-social-share-cards-generated-search-w810-h810-square-generated-png)
- [search-w810-h810.square.generated.webp](#file-social-share-cards-generated-search-w810-h810-square-generated-webp)
- [search-w900-h472.og.generated.mp4](#file-social-share-cards-generated-search-w900-h472-og-generated-mp4)
- [search-w900-h473.og.generated.gif](#file-social-share-cards-generated-search-w900-h473-og-generated-gif)
- [search-w900-h473.og.generated.png](#file-social-share-cards-generated-search-w900-h473-og-generated-png)
- [search-w900-h473.og.generated.webp](#file-social-share-cards-generated-search-w900-h473-og-generated-webp)
- [search-w900-h506.x.generated.gif](#file-social-share-cards-generated-search-w900-h506-x-generated-gif)
- [search-w900-h506.x.generated.mp4](#file-social-share-cards-generated-search-w900-h506-x-generated-mp4)
- [search-w900-h506.x.generated.png](#file-social-share-cards-generated-search-w900-h506-x-generated-png)
- [search-w900-h506.x.generated.webp](#file-social-share-cards-generated-search-w900-h506-x-generated-webp)
- [terms-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-terms-w1080-h1080-square-generated-gif)
- [terms-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-terms-w1080-h1080-square-generated-mp4)
- [terms-w1080-h1080.square.generated.png](#file-social-share-cards-generated-terms-w1080-h1080-square-generated-png)
- [terms-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-terms-w1080-h1080-square-generated-webp)
- [terms-w1200-h630.og.generated.gif](#file-social-share-cards-generated-terms-w1200-h630-og-generated-gif)
- [terms-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-terms-w1200-h630-og-generated-mp4)
- [terms-w1200-h630.og.generated.png](#file-social-share-cards-generated-terms-w1200-h630-og-generated-png)
- [terms-w1200-h630.og.generated.webp](#file-social-share-cards-generated-terms-w1200-h630-og-generated-webp)
- [terms-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-terms-w1200-h674-x-generated-mp4)
- [terms-w1200-h675.x.generated.gif](#file-social-share-cards-generated-terms-w1200-h675-x-generated-gif)
- [terms-w1200-h675.x.generated.png](#file-social-share-cards-generated-terms-w1200-h675-x-generated-png)
- [terms-w1200-h675.x.generated.webp](#file-social-share-cards-generated-terms-w1200-h675-x-generated-webp)
- [terms-w270-h270.square.generated.gif](#file-social-share-cards-generated-terms-w270-h270-square-generated-gif)
- [terms-w270-h270.square.generated.mp4](#file-social-share-cards-generated-terms-w270-h270-square-generated-mp4)
- [terms-w270-h270.square.generated.png](#file-social-share-cards-generated-terms-w270-h270-square-generated-png)
- [terms-w270-h270.square.generated.webp](#file-social-share-cards-generated-terms-w270-h270-square-generated-webp)
- [terms-w300-h158.og.generated.gif](#file-social-share-cards-generated-terms-w300-h158-og-generated-gif)
- [terms-w300-h158.og.generated.mp4](#file-social-share-cards-generated-terms-w300-h158-og-generated-mp4)
- [terms-w300-h158.og.generated.png](#file-social-share-cards-generated-terms-w300-h158-og-generated-png)
- [terms-w300-h158.og.generated.webp](#file-social-share-cards-generated-terms-w300-h158-og-generated-webp)
- [terms-w300-h168.x.generated.mp4](#file-social-share-cards-generated-terms-w300-h168-x-generated-mp4)
- [terms-w300-h169.x.generated.gif](#file-social-share-cards-generated-terms-w300-h169-x-generated-gif)
- [terms-w300-h169.x.generated.png](#file-social-share-cards-generated-terms-w300-h169-x-generated-png)
- [terms-w300-h169.x.generated.webp](#file-social-share-cards-generated-terms-w300-h169-x-generated-webp)
- [terms-w540-h540.square.generated.gif](#file-social-share-cards-generated-terms-w540-h540-square-generated-gif)
- [terms-w540-h540.square.generated.mp4](#file-social-share-cards-generated-terms-w540-h540-square-generated-mp4)
- [terms-w540-h540.square.generated.png](#file-social-share-cards-generated-terms-w540-h540-square-generated-png)
- [terms-w540-h540.square.generated.webp](#file-social-share-cards-generated-terms-w540-h540-square-generated-webp)
- [terms-w600-h314.og.generated.mp4](#file-social-share-cards-generated-terms-w600-h314-og-generated-mp4)
- [terms-w600-h315.og.generated.gif](#file-social-share-cards-generated-terms-w600-h315-og-generated-gif)
- [terms-w600-h315.og.generated.png](#file-social-share-cards-generated-terms-w600-h315-og-generated-png)
- [terms-w600-h315.og.generated.webp](#file-social-share-cards-generated-terms-w600-h315-og-generated-webp)
- [terms-w600-h338.x.generated.gif](#file-social-share-cards-generated-terms-w600-h338-x-generated-gif)
- [terms-w600-h338.x.generated.mp4](#file-social-share-cards-generated-terms-w600-h338-x-generated-mp4)
- [terms-w600-h338.x.generated.png](#file-social-share-cards-generated-terms-w600-h338-x-generated-png)
- [terms-w600-h338.x.generated.webp](#file-social-share-cards-generated-terms-w600-h338-x-generated-webp)
- [terms-w810-h810.square.generated.gif](#file-social-share-cards-generated-terms-w810-h810-square-generated-gif)
- [terms-w810-h810.square.generated.mp4](#file-social-share-cards-generated-terms-w810-h810-square-generated-mp4)
- [terms-w810-h810.square.generated.png](#file-social-share-cards-generated-terms-w810-h810-square-generated-png)
- [terms-w810-h810.square.generated.webp](#file-social-share-cards-generated-terms-w810-h810-square-generated-webp)
- [terms-w900-h472.og.generated.mp4](#file-social-share-cards-generated-terms-w900-h472-og-generated-mp4)
- [terms-w900-h473.og.generated.gif](#file-social-share-cards-generated-terms-w900-h473-og-generated-gif)
- [terms-w900-h473.og.generated.png](#file-social-share-cards-generated-terms-w900-h473-og-generated-png)
- [terms-w900-h473.og.generated.webp](#file-social-share-cards-generated-terms-w900-h473-og-generated-webp)
- [terms-w900-h506.x.generated.gif](#file-social-share-cards-generated-terms-w900-h506-x-generated-gif)
- [terms-w900-h506.x.generated.mp4](#file-social-share-cards-generated-terms-w900-h506-x-generated-mp4)
- [terms-w900-h506.x.generated.png](#file-social-share-cards-generated-terms-w900-h506-x-generated-png)
- [terms-w900-h506.x.generated.webp](#file-social-share-cards-generated-terms-w900-h506-x-generated-webp)
- [grammar](#folder-social-share-cards-grammar)

- [plugins](#folder-social-share-cards-grammar-plugins)

- [grammar.plugin.ts](#file-social-share-cards-grammar-plugins-grammar-plugin-ts)
- [shaders](#folder-social-share-cards-grammar-shaders)

- [grammar.shader.wgsl](#file-social-share-cards-grammar-shaders-grammar-shader-wgsl)
- [styles](#folder-social-share-cards-grammar-styles)

- [grammar.style.css](#file-social-share-cards-grammar-styles-grammar-style-css)
- [home](#folder-social-share-cards-home)

- [plugins](#folder-social-share-cards-home-plugins)

- [home.plugin.ts](#file-social-share-cards-home-plugins-home-plugin-ts)
- [information](#folder-social-share-cards-information)

- [plugins](#folder-social-share-cards-information-plugins)

- [information.plugin.ts](#file-social-share-cards-information-plugins-information-plugin-ts)
- [license](#folder-social-share-cards-license)

- [plugins](#folder-social-share-cards-license-plugins)

- [license.plugin.ts](#file-social-share-cards-license-plugins-license-plugin-ts)
- [methodology](#folder-social-share-cards-methodology)

- [plugins](#folder-social-share-cards-methodology-plugins)

- [methodology.plugin.ts](#file-social-share-cards-methodology-plugins-methodology-plugin-ts)
- [ontology](#folder-social-share-cards-ontology)

- [plugins](#folder-social-share-cards-ontology-plugins)

- [ontology.plugin.ts](#file-social-share-cards-ontology-plugins-ontology-plugin-ts)
- [privacy](#folder-social-share-cards-privacy)

- [plugins](#folder-social-share-cards-privacy-plugins)

- [privacy.plugin.ts](#file-social-share-cards-privacy-plugins-privacy-plugin-ts)
- [search](#folder-social-share-cards-search)

- [plugins](#folder-social-share-cards-search-plugins)

- [search.plugin.ts](#file-social-share-cards-search-plugins-search-plugin-ts)
- [terms](#folder-social-share-cards-terms)

- [plugins](#folder-social-share-cards-terms-plugins)

- [terms.plugin.ts](#file-social-share-cards-terms-plugins-terms-plugin-ts)
- [configuration](#folder-social-share-configuration)

- [configs](#folder-social-share-configuration-configs)

- [card.config.ts](#file-social-share-configuration-configs-card-config-ts)
- [constants](#folder-social-share-configuration-constants)

- [card.constants.ts](#file-social-share-configuration-constants-card-constants-ts)
- [data](#folder-social-share-configuration-data)

- [grammar.data.ts](#file-social-share-configuration-data-grammar-data-ts)
- [page.data.ts](#file-social-share-configuration-data-page-data-ts)
- [site.data.ts](#file-social-share-configuration-data-site-data-ts)
- [generated](#folder-social-share-configuration-generated)

- [share.generated.json](#file-social-share-configuration-generated-share-generated-json)
- [strings](#folder-social-share-configuration-strings)

- [card.strings.ts](#file-social-share-configuration-strings-card-strings-ts)
- [core](#folder-social-share-core)

- [adapters](#folder-social-share-core-adapters)

- [image.adapter.ts](#file-social-share-core-adapters-image-adapter-ts)
- [stage.adapter.ts](#file-social-share-core-adapters-stage-adapter-ts)
- [converters](#folder-social-share-core-converters)

- [filename.converter.ts](#file-social-share-core-converters-filename-converter-ts)
- [image.converter.ts](#file-social-share-core-converters-image-converter-ts)
- [style.converter.ts](#file-social-share-core-converters-style-converter-ts)
- [coordinators](#folder-social-share-core-coordinators)

- [card.coordinator.ts](#file-social-share-core-coordinators-card-coordinator-ts)
- [export.coordinator.ts](#file-social-share-core-coordinators-export-coordinator-ts)
- [evaluators](#folder-social-share-core-evaluators)

- [card.evaluator.ts](#file-social-share-core-evaluators-card-evaluator-ts)
- [card.fragment.evaluator.ts](#file-social-share-core-evaluators-card-fragment-evaluator-ts)
- [page.evaluator.ts](#file-social-share-core-evaluators-page-evaluator-ts)
- [factories](#folder-social-share-core-factories)

- [card.factory.ts](#file-social-share-core-factories-card-factory-ts)
- [field.factory.ts](#file-social-share-core-factories-field-factory-ts)
- [page.factory.ts](#file-social-share-core-factories-page-factory-ts)
- [ids](#folder-social-share-core-ids)

- [card.ids.ts](#file-social-share-core-ids-card-ids-ts)
- [loaders](#folder-social-share-core-loaders)

- [card.loader.ts](#file-social-share-core-loaders-card-loader-ts)
- [persistence](#folder-social-share-core-persistence)

- [export.persistence.ts](#file-social-share-core-persistence-export-persistence-ts)
- [image.persistence.ts](#file-social-share-core-persistence-image-persistence-ts)
- [plugins](#folder-social-share-core-plugins)

- [card.barrel.ts](#file-social-share-core-plugins-card-barrel-ts)
- [probes](#folder-social-share-core-probes)

- [image.probe.ts](#file-social-share-core-probes-image-probe-ts)
- [registries](#folder-social-share-core-registries)

- [card.registry.ts](#file-social-share-core-registries-card-registry-ts)
- [renderers](#folder-social-share-core-renderers)

- [grid.renderer.ts](#file-social-share-core-renderers-grid-renderer-ts)
- [image.renderer.ts](#file-social-share-core-renderers-image-renderer-ts)
- [shader.renderer.ts](#file-social-share-core-renderers-shader-renderer-ts)
- [stage.renderer.ts](#file-social-share-core-renderers-stage-renderer-ts)
- [reporters](#folder-social-share-core-reporters)

- [card.reporter.ts](#file-social-share-core-reporters-card-reporter-ts)
- [schemas](#folder-social-share-core-schemas)

- [card.schema.ts](#file-social-share-core-schemas-card-schema-ts)
- [shaders](#folder-social-share-core-shaders)

- [stage.shader.wgsl](#file-social-share-core-shaders-stage-shader-wgsl)
- [styles](#folder-social-share-core-styles)

- [page.style.css](#file-social-share-core-styles-page-style-css)
- [stage.style.css](#file-social-share-core-styles-stage-style-css)
- [timers](#folder-social-share-core-timers)

- [stage.timer.ts](#file-social-share-core-timers-stage-timer-ts)
- [validators](#folder-social-share-core-validators)

- [card.validator.ts](#file-social-share-core-validators-card-validator-ts)
- [loop.validator.ts](#file-social-share-core-validators-loop-validator-ts)
- [page.validator.ts](#file-social-share-core-validators-page-validator-ts)
- [runtime](#folder-social-share-runtime)

- [entrypoints](#folder-social-share-runtime-entrypoints)

- [card.entrypoint.ts](#file-social-share-runtime-entrypoints-card-entrypoint-ts)
- [stage.entrypoint.ts](#file-social-share-runtime-entrypoints-stage-entrypoint-ts)
- [validation.entrypoint.ts](#file-social-share-runtime-entrypoints-validation-entrypoint-ts)
- [types](#folder-social-share-types)

- [card.types.ts](#file-social-share-types-card-types-ts)
- [image.types.ts](#file-social-share-types-image-types-ts)
- [stage.types.ts](#file-social-share-types-stage-types-ts)
- [_manifest.json](#file-social-share-manifest-json)
- [index.html](#file-social-share-index-html)
- [package.json](#file-social-share-package-json)
- [README.md](#file-social-share-readme-md)
- [tsconfig.json](#file-social-share-tsconfig-json)
- [vite.config.ts](#file-social-share-vite-config-ts)
- [tsconfig.base.json](#file-social-share-tsconfig-base-json)

## root

A **member** holding **643** files, **3983** lines of code, **794** definitions and **224** call edges.

### Stats

Files 643

Lines of code 3983

Blank lines 586

Bytes 1292649003

Definitions 794

Exported 461

Callable 211

Call edges 224

isolated flow 622

leaf flow 70

relay flow 59

entry flow 43

Findings no anomalies

the folder's walk 35 steps

### Folders

[cards](#folder-social-share-cards)

A **container** holding **590** files, **121** lines of code, **0** definitions and **0** call edges.

[configuration](#folder-social-share-configuration)

A **container** holding **7** files, **384** lines of code, **168** definitions and **0** call edges.

[core](#folder-social-share-core)

A **container** holding **33** files, **2563** lines of code, **528** definitions and **210** call edges.

[runtime](#folder-social-share-runtime)

A **container** holding **3** files, **268** lines of code, **44** definitions and **14** call edges.

[types](#folder-social-share-types)

A **container** holding **3** files, **268** lines of code, **54** definitions and **0** call edges.

### Files

[_manifest.json](#file-social-share-manifest-json)

- outside the naming grammar
- 143 lines of code
- 0 definitions
- 0 call edges

[index.html](#file-social-share-index-html)

- outside the naming grammar
- 12 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-social-share-package-json)

- outside the naming grammar
- 34 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-social-share-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 113 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-social-share-tsconfig-json)

- outside the naming grammar
- 29 lines of code
- 0 definitions
- 0 call edges

[vite.config.ts](#file-social-share-vite-config-ts)

- outside the naming grammar
- 12 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-social-share-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 143

Blank lines 0

Bytes 14165

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.20bee6d9651875d779fc70b41e4ad8a0d8b8ca24fbb4c968c53d670237aea304.generated.txt)

[root](#folder-social-share)

## index.html

- outside the naming grammar

### Stats

Files 1

Lines of code 12

Blank lines 0

Bytes 357

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.622562a5e1931df047bc93f006378e8c4f7165349fb5a889ba2a62521596fe7e.generated.txt)

[root](#folder-social-share)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 34

Blank lines 0

Bytes 1142

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b6dc68f920c1360bef305f7675965b47f86d5d07f818c3feaf3f53d74c7b67de.generated.txt)

[root](#folder-social-share)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 113

Blank lines 68

Bytes 10196

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Document

Headings 15

Mermaid blocks 0

Path references 10

Reference constructs 0

Frontmatter fields 0

spine:1
**spine** · document has no --- frontmatter header

bare-path:50
**conventions** · path in prose must be a code span — expected: `_code.info.generated/mermaid-charts.generated.md`

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.219cef091a4726659104389d792719b6d805c0acf9e4e716ea57c0b829c1ed18.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.219cef091a4726659104389d792719b6d805c0acf9e4e716ea57c0b829c1ed18.generated.txt)

[root](#folder-social-share)

## tsconfig.json

- outside the naming grammar

### Stats

Files 1

Lines of code 29

Blank lines 0

Bytes 599

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ea9ad01618641e9f60e459acd2661eadfe59249d65c38ae273797a883d97a4e2.generated.txt)

[root](#folder-social-share)

## vite.config.ts

- outside the naming grammar

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 663

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 35 steps

### Syntax kinds

identifier 13

string 9

string_fragment 9

pair 7

property_identifier 7

call_expression 6

arguments 6

import_statement 5

### Once only

program 1

export_statement 1

arrow_function 1

formal_parameters 1

required_parameter 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c61a108d61a6a4b80975e573eb2c510c37b350d939c2868401cf3561312b91ca.generated.txt)

[root](#folder-social-share)

## tsconfig.base.json

- outside the naming grammar
- inherited from above the member

### Stats

Files 1

Lines of code 36

Blank lines 0

Bytes 1218

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.00151b1910aba049ec2b7f4abec0275996b93d456b095cf573e2d1fbfad87396.generated.txt)

[root](#folder-social-share)

## cards

A **container** holding **590** files, **121** lines of code, **0** definitions and **0** call edges.

### Stats

Files 590

Lines of code 121

Blank lines 13

Bytes 1292480967

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the folder's walk 271 steps

### Folders

[anatomy](#folder-social-share-cards-anatomy)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[architecture](#folder-social-share-cards-architecture)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[faq](#folder-social-share-cards-faq)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[generated](#folder-social-share-cards-generated)

A **subject** holding **576** files, **0** lines of code, **0** definitions and **0** call edges.

[grammar](#folder-social-share-cards-grammar)

A **subject** holding **3** files, **66** lines of code, **0** definitions and **0** call edges.

[home](#folder-social-share-cards-home)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[information](#folder-social-share-cards-information)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[license](#folder-social-share-cards-license)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[methodology](#folder-social-share-cards-methodology)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[ontology](#folder-social-share-cards-ontology)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[privacy](#folder-social-share-cards-privacy)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[search](#folder-social-share-cards-search)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[terms](#folder-social-share-cards-terms)

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards)

## anatomy

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 335

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-anatomy-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [anatomy](#folder-social-share-cards-anatomy)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 335

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[anatomy.plugin.ts](#file-social-share-cards-anatomy-plugins-anatomy-plugin-ts)

- Subject: anatomy
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [anatomy](#folder-social-share-cards-anatomy) [plugins](#folder-social-share-cards-anatomy-plugins)

## anatomy.plugin.ts

- Subject: anatomy
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 335

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b15a46aed33b2e7a0560168ff3571738fbffa308fa480c3b45b899cf38f94890.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## architecture

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 355

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-architecture-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [architecture](#folder-social-share-cards-architecture)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 355

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[architecture.plugin.ts](#file-social-share-cards-architecture-plugins-architecture-plugin-ts)

- Subject: architecture
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [architecture](#folder-social-share-cards-architecture) [plugins](#folder-social-share-cards-architecture-plugins)

## architecture.plugin.ts

- Subject: architecture
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 355

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.81995dd9478126229616583ef4998fd3d59d62d07f7949afaacf85a20fad37f1.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## faq

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 319

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-faq-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [faq](#folder-social-share-cards-faq)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 319

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[faq.plugin.ts](#file-social-share-cards-faq-plugins-faq-plugin-ts)

- Subject: faq
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [faq](#folder-social-share-cards-faq) [plugins](#folder-social-share-cards-faq-plugins)

## faq.plugin.ts

- Subject: faq
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 319

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.83f95f1273c645f8dd4ce01f32304bdc49d0ada72570a83061bdc370013f27f1.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## generated

A **subject** holding **576** files, **0** lines of code, **0** definitions and **0** call edges.

### Stats

Files 576

Lines of code 0

Blank lines 0

Bytes 1292474497

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[anatomy-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-anatomy-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-anatomy-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1080-h1080.square.generated.png](#file-social-share-cards-generated-anatomy-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-anatomy-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1200-h630.og.generated.gif](#file-social-share-cards-generated-anatomy-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-anatomy-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1200-h630.og.generated.png](#file-social-share-cards-generated-anatomy-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1200-h630.og.generated.webp](#file-social-share-cards-generated-anatomy-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-anatomy-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1200-h675.x.generated.gif](#file-social-share-cards-generated-anatomy-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1200-h675.x.generated.png](#file-social-share-cards-generated-anatomy-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w1200-h675.x.generated.webp](#file-social-share-cards-generated-anatomy-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w270-h270.square.generated.gif](#file-social-share-cards-generated-anatomy-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w270-h270.square.generated.mp4](#file-social-share-cards-generated-anatomy-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w270-h270.square.generated.png](#file-social-share-cards-generated-anatomy-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w270-h270.square.generated.webp](#file-social-share-cards-generated-anatomy-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w300-h158.og.generated.gif](#file-social-share-cards-generated-anatomy-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w300-h158.og.generated.mp4](#file-social-share-cards-generated-anatomy-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w300-h158.og.generated.png](#file-social-share-cards-generated-anatomy-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w300-h158.og.generated.webp](#file-social-share-cards-generated-anatomy-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w300-h168.x.generated.mp4](#file-social-share-cards-generated-anatomy-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w300-h169.x.generated.gif](#file-social-share-cards-generated-anatomy-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w300-h169.x.generated.png](#file-social-share-cards-generated-anatomy-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w300-h169.x.generated.webp](#file-social-share-cards-generated-anatomy-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w540-h540.square.generated.gif](#file-social-share-cards-generated-anatomy-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w540-h540.square.generated.mp4](#file-social-share-cards-generated-anatomy-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w540-h540.square.generated.png](#file-social-share-cards-generated-anatomy-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w540-h540.square.generated.webp](#file-social-share-cards-generated-anatomy-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w600-h314.og.generated.mp4](#file-social-share-cards-generated-anatomy-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w600-h315.og.generated.gif](#file-social-share-cards-generated-anatomy-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w600-h315.og.generated.png](#file-social-share-cards-generated-anatomy-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w600-h315.og.generated.webp](#file-social-share-cards-generated-anatomy-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w600-h338.x.generated.gif](#file-social-share-cards-generated-anatomy-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w600-h338.x.generated.mp4](#file-social-share-cards-generated-anatomy-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w600-h338.x.generated.png](#file-social-share-cards-generated-anatomy-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w600-h338.x.generated.webp](#file-social-share-cards-generated-anatomy-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w810-h810.square.generated.gif](#file-social-share-cards-generated-anatomy-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w810-h810.square.generated.mp4](#file-social-share-cards-generated-anatomy-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w810-h810.square.generated.png](#file-social-share-cards-generated-anatomy-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w810-h810.square.generated.webp](#file-social-share-cards-generated-anatomy-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w900-h472.og.generated.mp4](#file-social-share-cards-generated-anatomy-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w900-h473.og.generated.gif](#file-social-share-cards-generated-anatomy-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w900-h473.og.generated.png](#file-social-share-cards-generated-anatomy-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w900-h473.og.generated.webp](#file-social-share-cards-generated-anatomy-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w900-h506.x.generated.gif](#file-social-share-cards-generated-anatomy-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w900-h506.x.generated.mp4](#file-social-share-cards-generated-anatomy-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w900-h506.x.generated.png](#file-social-share-cards-generated-anatomy-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[anatomy-w900-h506.x.generated.webp](#file-social-share-cards-generated-anatomy-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-architecture-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-architecture-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1080-h1080.square.generated.png](#file-social-share-cards-generated-architecture-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-architecture-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1200-h630.og.generated.gif](#file-social-share-cards-generated-architecture-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-architecture-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1200-h630.og.generated.png](#file-social-share-cards-generated-architecture-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1200-h630.og.generated.webp](#file-social-share-cards-generated-architecture-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-architecture-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1200-h675.x.generated.gif](#file-social-share-cards-generated-architecture-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1200-h675.x.generated.png](#file-social-share-cards-generated-architecture-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w1200-h675.x.generated.webp](#file-social-share-cards-generated-architecture-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w270-h270.square.generated.gif](#file-social-share-cards-generated-architecture-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w270-h270.square.generated.mp4](#file-social-share-cards-generated-architecture-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w270-h270.square.generated.png](#file-social-share-cards-generated-architecture-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w270-h270.square.generated.webp](#file-social-share-cards-generated-architecture-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w300-h158.og.generated.gif](#file-social-share-cards-generated-architecture-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w300-h158.og.generated.mp4](#file-social-share-cards-generated-architecture-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w300-h158.og.generated.png](#file-social-share-cards-generated-architecture-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w300-h158.og.generated.webp](#file-social-share-cards-generated-architecture-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w300-h168.x.generated.mp4](#file-social-share-cards-generated-architecture-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w300-h169.x.generated.gif](#file-social-share-cards-generated-architecture-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w300-h169.x.generated.png](#file-social-share-cards-generated-architecture-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w300-h169.x.generated.webp](#file-social-share-cards-generated-architecture-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w540-h540.square.generated.gif](#file-social-share-cards-generated-architecture-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w540-h540.square.generated.mp4](#file-social-share-cards-generated-architecture-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w540-h540.square.generated.png](#file-social-share-cards-generated-architecture-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w540-h540.square.generated.webp](#file-social-share-cards-generated-architecture-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w600-h314.og.generated.mp4](#file-social-share-cards-generated-architecture-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w600-h315.og.generated.gif](#file-social-share-cards-generated-architecture-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w600-h315.og.generated.png](#file-social-share-cards-generated-architecture-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w600-h315.og.generated.webp](#file-social-share-cards-generated-architecture-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w600-h338.x.generated.gif](#file-social-share-cards-generated-architecture-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w600-h338.x.generated.mp4](#file-social-share-cards-generated-architecture-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w600-h338.x.generated.png](#file-social-share-cards-generated-architecture-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w600-h338.x.generated.webp](#file-social-share-cards-generated-architecture-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w810-h810.square.generated.gif](#file-social-share-cards-generated-architecture-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w810-h810.square.generated.mp4](#file-social-share-cards-generated-architecture-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w810-h810.square.generated.png](#file-social-share-cards-generated-architecture-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w810-h810.square.generated.webp](#file-social-share-cards-generated-architecture-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w900-h472.og.generated.mp4](#file-social-share-cards-generated-architecture-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w900-h473.og.generated.gif](#file-social-share-cards-generated-architecture-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w900-h473.og.generated.png](#file-social-share-cards-generated-architecture-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w900-h473.og.generated.webp](#file-social-share-cards-generated-architecture-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w900-h506.x.generated.gif](#file-social-share-cards-generated-architecture-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w900-h506.x.generated.mp4](#file-social-share-cards-generated-architecture-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w900-h506.x.generated.png](#file-social-share-cards-generated-architecture-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[architecture-w900-h506.x.generated.webp](#file-social-share-cards-generated-architecture-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-faq-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-faq-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1080-h1080.square.generated.png](#file-social-share-cards-generated-faq-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-faq-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1200-h630.og.generated.gif](#file-social-share-cards-generated-faq-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-faq-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1200-h630.og.generated.png](#file-social-share-cards-generated-faq-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1200-h630.og.generated.webp](#file-social-share-cards-generated-faq-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-faq-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1200-h675.x.generated.gif](#file-social-share-cards-generated-faq-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1200-h675.x.generated.png](#file-social-share-cards-generated-faq-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w1200-h675.x.generated.webp](#file-social-share-cards-generated-faq-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w270-h270.square.generated.gif](#file-social-share-cards-generated-faq-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w270-h270.square.generated.mp4](#file-social-share-cards-generated-faq-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w270-h270.square.generated.png](#file-social-share-cards-generated-faq-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w270-h270.square.generated.webp](#file-social-share-cards-generated-faq-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w300-h158.og.generated.gif](#file-social-share-cards-generated-faq-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w300-h158.og.generated.mp4](#file-social-share-cards-generated-faq-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w300-h158.og.generated.png](#file-social-share-cards-generated-faq-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w300-h158.og.generated.webp](#file-social-share-cards-generated-faq-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w300-h168.x.generated.mp4](#file-social-share-cards-generated-faq-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w300-h169.x.generated.gif](#file-social-share-cards-generated-faq-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w300-h169.x.generated.png](#file-social-share-cards-generated-faq-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w300-h169.x.generated.webp](#file-social-share-cards-generated-faq-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w540-h540.square.generated.gif](#file-social-share-cards-generated-faq-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w540-h540.square.generated.mp4](#file-social-share-cards-generated-faq-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w540-h540.square.generated.png](#file-social-share-cards-generated-faq-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w540-h540.square.generated.webp](#file-social-share-cards-generated-faq-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w600-h314.og.generated.mp4](#file-social-share-cards-generated-faq-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w600-h315.og.generated.gif](#file-social-share-cards-generated-faq-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w600-h315.og.generated.png](#file-social-share-cards-generated-faq-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w600-h315.og.generated.webp](#file-social-share-cards-generated-faq-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w600-h338.x.generated.gif](#file-social-share-cards-generated-faq-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w600-h338.x.generated.mp4](#file-social-share-cards-generated-faq-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w600-h338.x.generated.png](#file-social-share-cards-generated-faq-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w600-h338.x.generated.webp](#file-social-share-cards-generated-faq-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w810-h810.square.generated.gif](#file-social-share-cards-generated-faq-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w810-h810.square.generated.mp4](#file-social-share-cards-generated-faq-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w810-h810.square.generated.png](#file-social-share-cards-generated-faq-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w810-h810.square.generated.webp](#file-social-share-cards-generated-faq-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w900-h472.og.generated.mp4](#file-social-share-cards-generated-faq-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w900-h473.og.generated.gif](#file-social-share-cards-generated-faq-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w900-h473.og.generated.png](#file-social-share-cards-generated-faq-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w900-h473.og.generated.webp](#file-social-share-cards-generated-faq-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w900-h506.x.generated.gif](#file-social-share-cards-generated-faq-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w900-h506.x.generated.mp4](#file-social-share-cards-generated-faq-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w900-h506.x.generated.png](#file-social-share-cards-generated-faq-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[faq-w900-h506.x.generated.webp](#file-social-share-cards-generated-faq-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-grammar-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-grammar-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1080-h1080.square.generated.png](#file-social-share-cards-generated-grammar-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-grammar-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1200-h630.og.generated.gif](#file-social-share-cards-generated-grammar-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-grammar-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1200-h630.og.generated.png](#file-social-share-cards-generated-grammar-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1200-h630.og.generated.webp](#file-social-share-cards-generated-grammar-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-grammar-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1200-h675.x.generated.gif](#file-social-share-cards-generated-grammar-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1200-h675.x.generated.png](#file-social-share-cards-generated-grammar-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w1200-h675.x.generated.webp](#file-social-share-cards-generated-grammar-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w270-h270.square.generated.gif](#file-social-share-cards-generated-grammar-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w270-h270.square.generated.mp4](#file-social-share-cards-generated-grammar-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w270-h270.square.generated.png](#file-social-share-cards-generated-grammar-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w270-h270.square.generated.webp](#file-social-share-cards-generated-grammar-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w300-h158.og.generated.gif](#file-social-share-cards-generated-grammar-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w300-h158.og.generated.mp4](#file-social-share-cards-generated-grammar-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w300-h158.og.generated.png](#file-social-share-cards-generated-grammar-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w300-h158.og.generated.webp](#file-social-share-cards-generated-grammar-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w300-h168.x.generated.mp4](#file-social-share-cards-generated-grammar-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w300-h169.x.generated.gif](#file-social-share-cards-generated-grammar-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w300-h169.x.generated.png](#file-social-share-cards-generated-grammar-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w300-h169.x.generated.webp](#file-social-share-cards-generated-grammar-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w540-h540.square.generated.gif](#file-social-share-cards-generated-grammar-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w540-h540.square.generated.mp4](#file-social-share-cards-generated-grammar-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w540-h540.square.generated.png](#file-social-share-cards-generated-grammar-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w540-h540.square.generated.webp](#file-social-share-cards-generated-grammar-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w600-h314.og.generated.mp4](#file-social-share-cards-generated-grammar-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w600-h315.og.generated.gif](#file-social-share-cards-generated-grammar-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w600-h315.og.generated.png](#file-social-share-cards-generated-grammar-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w600-h315.og.generated.webp](#file-social-share-cards-generated-grammar-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w600-h338.x.generated.gif](#file-social-share-cards-generated-grammar-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w600-h338.x.generated.mp4](#file-social-share-cards-generated-grammar-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w600-h338.x.generated.png](#file-social-share-cards-generated-grammar-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w600-h338.x.generated.webp](#file-social-share-cards-generated-grammar-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w810-h810.square.generated.gif](#file-social-share-cards-generated-grammar-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w810-h810.square.generated.mp4](#file-social-share-cards-generated-grammar-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w810-h810.square.generated.png](#file-social-share-cards-generated-grammar-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w810-h810.square.generated.webp](#file-social-share-cards-generated-grammar-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w900-h472.og.generated.mp4](#file-social-share-cards-generated-grammar-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w900-h473.og.generated.gif](#file-social-share-cards-generated-grammar-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w900-h473.og.generated.png](#file-social-share-cards-generated-grammar-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w900-h473.og.generated.webp](#file-social-share-cards-generated-grammar-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w900-h506.x.generated.gif](#file-social-share-cards-generated-grammar-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w900-h506.x.generated.mp4](#file-social-share-cards-generated-grammar-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w900-h506.x.generated.png](#file-social-share-cards-generated-grammar-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[grammar-w900-h506.x.generated.webp](#file-social-share-cards-generated-grammar-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-home-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-home-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1080-h1080.square.generated.png](#file-social-share-cards-generated-home-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-home-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1200-h630.og.generated.gif](#file-social-share-cards-generated-home-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-home-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1200-h630.og.generated.png](#file-social-share-cards-generated-home-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1200-h630.og.generated.webp](#file-social-share-cards-generated-home-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-home-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1200-h675.x.generated.gif](#file-social-share-cards-generated-home-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1200-h675.x.generated.png](#file-social-share-cards-generated-home-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w1200-h675.x.generated.webp](#file-social-share-cards-generated-home-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w270-h270.square.generated.gif](#file-social-share-cards-generated-home-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w270-h270.square.generated.mp4](#file-social-share-cards-generated-home-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w270-h270.square.generated.png](#file-social-share-cards-generated-home-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w270-h270.square.generated.webp](#file-social-share-cards-generated-home-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w300-h158.og.generated.gif](#file-social-share-cards-generated-home-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w300-h158.og.generated.mp4](#file-social-share-cards-generated-home-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w300-h158.og.generated.png](#file-social-share-cards-generated-home-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w300-h158.og.generated.webp](#file-social-share-cards-generated-home-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w300-h168.x.generated.mp4](#file-social-share-cards-generated-home-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w300-h169.x.generated.gif](#file-social-share-cards-generated-home-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w300-h169.x.generated.png](#file-social-share-cards-generated-home-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w300-h169.x.generated.webp](#file-social-share-cards-generated-home-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w540-h540.square.generated.gif](#file-social-share-cards-generated-home-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w540-h540.square.generated.mp4](#file-social-share-cards-generated-home-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w540-h540.square.generated.png](#file-social-share-cards-generated-home-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w540-h540.square.generated.webp](#file-social-share-cards-generated-home-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w600-h314.og.generated.mp4](#file-social-share-cards-generated-home-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w600-h315.og.generated.gif](#file-social-share-cards-generated-home-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w600-h315.og.generated.png](#file-social-share-cards-generated-home-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w600-h315.og.generated.webp](#file-social-share-cards-generated-home-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w600-h338.x.generated.gif](#file-social-share-cards-generated-home-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w600-h338.x.generated.mp4](#file-social-share-cards-generated-home-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w600-h338.x.generated.png](#file-social-share-cards-generated-home-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w600-h338.x.generated.webp](#file-social-share-cards-generated-home-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w810-h810.square.generated.gif](#file-social-share-cards-generated-home-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w810-h810.square.generated.mp4](#file-social-share-cards-generated-home-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w810-h810.square.generated.png](#file-social-share-cards-generated-home-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w810-h810.square.generated.webp](#file-social-share-cards-generated-home-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w900-h472.og.generated.mp4](#file-social-share-cards-generated-home-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w900-h473.og.generated.gif](#file-social-share-cards-generated-home-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w900-h473.og.generated.png](#file-social-share-cards-generated-home-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w900-h473.og.generated.webp](#file-social-share-cards-generated-home-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w900-h506.x.generated.gif](#file-social-share-cards-generated-home-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w900-h506.x.generated.mp4](#file-social-share-cards-generated-home-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w900-h506.x.generated.png](#file-social-share-cards-generated-home-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[home-w900-h506.x.generated.webp](#file-social-share-cards-generated-home-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-information-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-information-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1080-h1080.square.generated.png](#file-social-share-cards-generated-information-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-information-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1200-h630.og.generated.gif](#file-social-share-cards-generated-information-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-information-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1200-h630.og.generated.png](#file-social-share-cards-generated-information-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1200-h630.og.generated.webp](#file-social-share-cards-generated-information-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-information-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1200-h675.x.generated.gif](#file-social-share-cards-generated-information-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1200-h675.x.generated.png](#file-social-share-cards-generated-information-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w1200-h675.x.generated.webp](#file-social-share-cards-generated-information-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w270-h270.square.generated.gif](#file-social-share-cards-generated-information-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w270-h270.square.generated.mp4](#file-social-share-cards-generated-information-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w270-h270.square.generated.png](#file-social-share-cards-generated-information-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w270-h270.square.generated.webp](#file-social-share-cards-generated-information-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w300-h158.og.generated.gif](#file-social-share-cards-generated-information-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w300-h158.og.generated.mp4](#file-social-share-cards-generated-information-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w300-h158.og.generated.png](#file-social-share-cards-generated-information-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w300-h158.og.generated.webp](#file-social-share-cards-generated-information-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w300-h168.x.generated.mp4](#file-social-share-cards-generated-information-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w300-h169.x.generated.gif](#file-social-share-cards-generated-information-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w300-h169.x.generated.png](#file-social-share-cards-generated-information-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w300-h169.x.generated.webp](#file-social-share-cards-generated-information-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w540-h540.square.generated.gif](#file-social-share-cards-generated-information-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w540-h540.square.generated.mp4](#file-social-share-cards-generated-information-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w540-h540.square.generated.png](#file-social-share-cards-generated-information-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w540-h540.square.generated.webp](#file-social-share-cards-generated-information-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w600-h314.og.generated.mp4](#file-social-share-cards-generated-information-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w600-h315.og.generated.gif](#file-social-share-cards-generated-information-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w600-h315.og.generated.png](#file-social-share-cards-generated-information-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w600-h315.og.generated.webp](#file-social-share-cards-generated-information-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w600-h338.x.generated.gif](#file-social-share-cards-generated-information-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w600-h338.x.generated.mp4](#file-social-share-cards-generated-information-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w600-h338.x.generated.png](#file-social-share-cards-generated-information-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w600-h338.x.generated.webp](#file-social-share-cards-generated-information-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w810-h810.square.generated.gif](#file-social-share-cards-generated-information-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w810-h810.square.generated.mp4](#file-social-share-cards-generated-information-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w810-h810.square.generated.png](#file-social-share-cards-generated-information-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w810-h810.square.generated.webp](#file-social-share-cards-generated-information-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w900-h472.og.generated.mp4](#file-social-share-cards-generated-information-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w900-h473.og.generated.gif](#file-social-share-cards-generated-information-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w900-h473.og.generated.png](#file-social-share-cards-generated-information-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w900-h473.og.generated.webp](#file-social-share-cards-generated-information-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w900-h506.x.generated.gif](#file-social-share-cards-generated-information-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w900-h506.x.generated.mp4](#file-social-share-cards-generated-information-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w900-h506.x.generated.png](#file-social-share-cards-generated-information-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[information-w900-h506.x.generated.webp](#file-social-share-cards-generated-information-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-license-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-license-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1080-h1080.square.generated.png](#file-social-share-cards-generated-license-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-license-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1200-h630.og.generated.gif](#file-social-share-cards-generated-license-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-license-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1200-h630.og.generated.png](#file-social-share-cards-generated-license-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1200-h630.og.generated.webp](#file-social-share-cards-generated-license-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-license-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1200-h675.x.generated.gif](#file-social-share-cards-generated-license-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1200-h675.x.generated.png](#file-social-share-cards-generated-license-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w1200-h675.x.generated.webp](#file-social-share-cards-generated-license-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w270-h270.square.generated.gif](#file-social-share-cards-generated-license-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w270-h270.square.generated.mp4](#file-social-share-cards-generated-license-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w270-h270.square.generated.png](#file-social-share-cards-generated-license-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w270-h270.square.generated.webp](#file-social-share-cards-generated-license-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w300-h158.og.generated.gif](#file-social-share-cards-generated-license-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w300-h158.og.generated.mp4](#file-social-share-cards-generated-license-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w300-h158.og.generated.png](#file-social-share-cards-generated-license-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w300-h158.og.generated.webp](#file-social-share-cards-generated-license-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w300-h168.x.generated.mp4](#file-social-share-cards-generated-license-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w300-h169.x.generated.gif](#file-social-share-cards-generated-license-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w300-h169.x.generated.png](#file-social-share-cards-generated-license-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w300-h169.x.generated.webp](#file-social-share-cards-generated-license-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w540-h540.square.generated.gif](#file-social-share-cards-generated-license-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w540-h540.square.generated.mp4](#file-social-share-cards-generated-license-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w540-h540.square.generated.png](#file-social-share-cards-generated-license-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w540-h540.square.generated.webp](#file-social-share-cards-generated-license-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w600-h314.og.generated.mp4](#file-social-share-cards-generated-license-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w600-h315.og.generated.gif](#file-social-share-cards-generated-license-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w600-h315.og.generated.png](#file-social-share-cards-generated-license-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w600-h315.og.generated.webp](#file-social-share-cards-generated-license-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w600-h338.x.generated.gif](#file-social-share-cards-generated-license-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w600-h338.x.generated.mp4](#file-social-share-cards-generated-license-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w600-h338.x.generated.png](#file-social-share-cards-generated-license-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w600-h338.x.generated.webp](#file-social-share-cards-generated-license-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w810-h810.square.generated.gif](#file-social-share-cards-generated-license-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w810-h810.square.generated.mp4](#file-social-share-cards-generated-license-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w810-h810.square.generated.png](#file-social-share-cards-generated-license-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w810-h810.square.generated.webp](#file-social-share-cards-generated-license-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w900-h472.og.generated.mp4](#file-social-share-cards-generated-license-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w900-h473.og.generated.gif](#file-social-share-cards-generated-license-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w900-h473.og.generated.png](#file-social-share-cards-generated-license-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w900-h473.og.generated.webp](#file-social-share-cards-generated-license-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w900-h506.x.generated.gif](#file-social-share-cards-generated-license-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w900-h506.x.generated.mp4](#file-social-share-cards-generated-license-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w900-h506.x.generated.png](#file-social-share-cards-generated-license-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[license-w900-h506.x.generated.webp](#file-social-share-cards-generated-license-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-methodology-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-methodology-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1080-h1080.square.generated.png](#file-social-share-cards-generated-methodology-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-methodology-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1200-h630.og.generated.gif](#file-social-share-cards-generated-methodology-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-methodology-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1200-h630.og.generated.png](#file-social-share-cards-generated-methodology-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1200-h630.og.generated.webp](#file-social-share-cards-generated-methodology-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-methodology-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1200-h675.x.generated.gif](#file-social-share-cards-generated-methodology-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1200-h675.x.generated.png](#file-social-share-cards-generated-methodology-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w1200-h675.x.generated.webp](#file-social-share-cards-generated-methodology-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w270-h270.square.generated.gif](#file-social-share-cards-generated-methodology-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w270-h270.square.generated.mp4](#file-social-share-cards-generated-methodology-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w270-h270.square.generated.png](#file-social-share-cards-generated-methodology-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w270-h270.square.generated.webp](#file-social-share-cards-generated-methodology-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w300-h158.og.generated.gif](#file-social-share-cards-generated-methodology-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w300-h158.og.generated.mp4](#file-social-share-cards-generated-methodology-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w300-h158.og.generated.png](#file-social-share-cards-generated-methodology-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w300-h158.og.generated.webp](#file-social-share-cards-generated-methodology-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w300-h168.x.generated.mp4](#file-social-share-cards-generated-methodology-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w300-h169.x.generated.gif](#file-social-share-cards-generated-methodology-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w300-h169.x.generated.png](#file-social-share-cards-generated-methodology-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w300-h169.x.generated.webp](#file-social-share-cards-generated-methodology-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w540-h540.square.generated.gif](#file-social-share-cards-generated-methodology-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w540-h540.square.generated.mp4](#file-social-share-cards-generated-methodology-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w540-h540.square.generated.png](#file-social-share-cards-generated-methodology-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w540-h540.square.generated.webp](#file-social-share-cards-generated-methodology-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w600-h314.og.generated.mp4](#file-social-share-cards-generated-methodology-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w600-h315.og.generated.gif](#file-social-share-cards-generated-methodology-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w600-h315.og.generated.png](#file-social-share-cards-generated-methodology-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w600-h315.og.generated.webp](#file-social-share-cards-generated-methodology-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w600-h338.x.generated.gif](#file-social-share-cards-generated-methodology-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w600-h338.x.generated.mp4](#file-social-share-cards-generated-methodology-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w600-h338.x.generated.png](#file-social-share-cards-generated-methodology-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w600-h338.x.generated.webp](#file-social-share-cards-generated-methodology-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w810-h810.square.generated.gif](#file-social-share-cards-generated-methodology-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w810-h810.square.generated.mp4](#file-social-share-cards-generated-methodology-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w810-h810.square.generated.png](#file-social-share-cards-generated-methodology-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w810-h810.square.generated.webp](#file-social-share-cards-generated-methodology-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w900-h472.og.generated.mp4](#file-social-share-cards-generated-methodology-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w900-h473.og.generated.gif](#file-social-share-cards-generated-methodology-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w900-h473.og.generated.png](#file-social-share-cards-generated-methodology-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w900-h473.og.generated.webp](#file-social-share-cards-generated-methodology-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w900-h506.x.generated.gif](#file-social-share-cards-generated-methodology-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w900-h506.x.generated.mp4](#file-social-share-cards-generated-methodology-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w900-h506.x.generated.png](#file-social-share-cards-generated-methodology-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[methodology-w900-h506.x.generated.webp](#file-social-share-cards-generated-methodology-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-ontology-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-ontology-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1080-h1080.square.generated.png](#file-social-share-cards-generated-ontology-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-ontology-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1200-h630.og.generated.gif](#file-social-share-cards-generated-ontology-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-ontology-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1200-h630.og.generated.png](#file-social-share-cards-generated-ontology-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1200-h630.og.generated.webp](#file-social-share-cards-generated-ontology-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-ontology-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1200-h675.x.generated.gif](#file-social-share-cards-generated-ontology-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1200-h675.x.generated.png](#file-social-share-cards-generated-ontology-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w1200-h675.x.generated.webp](#file-social-share-cards-generated-ontology-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w270-h270.square.generated.gif](#file-social-share-cards-generated-ontology-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w270-h270.square.generated.mp4](#file-social-share-cards-generated-ontology-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w270-h270.square.generated.png](#file-social-share-cards-generated-ontology-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w270-h270.square.generated.webp](#file-social-share-cards-generated-ontology-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w300-h158.og.generated.gif](#file-social-share-cards-generated-ontology-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w300-h158.og.generated.mp4](#file-social-share-cards-generated-ontology-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w300-h158.og.generated.png](#file-social-share-cards-generated-ontology-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w300-h158.og.generated.webp](#file-social-share-cards-generated-ontology-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w300-h168.x.generated.mp4](#file-social-share-cards-generated-ontology-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w300-h169.x.generated.gif](#file-social-share-cards-generated-ontology-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w300-h169.x.generated.png](#file-social-share-cards-generated-ontology-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w300-h169.x.generated.webp](#file-social-share-cards-generated-ontology-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w540-h540.square.generated.gif](#file-social-share-cards-generated-ontology-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w540-h540.square.generated.mp4](#file-social-share-cards-generated-ontology-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w540-h540.square.generated.png](#file-social-share-cards-generated-ontology-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w540-h540.square.generated.webp](#file-social-share-cards-generated-ontology-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w600-h314.og.generated.mp4](#file-social-share-cards-generated-ontology-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w600-h315.og.generated.gif](#file-social-share-cards-generated-ontology-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w600-h315.og.generated.png](#file-social-share-cards-generated-ontology-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w600-h315.og.generated.webp](#file-social-share-cards-generated-ontology-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w600-h338.x.generated.gif](#file-social-share-cards-generated-ontology-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w600-h338.x.generated.mp4](#file-social-share-cards-generated-ontology-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w600-h338.x.generated.png](#file-social-share-cards-generated-ontology-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w600-h338.x.generated.webp](#file-social-share-cards-generated-ontology-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w810-h810.square.generated.gif](#file-social-share-cards-generated-ontology-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w810-h810.square.generated.mp4](#file-social-share-cards-generated-ontology-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w810-h810.square.generated.png](#file-social-share-cards-generated-ontology-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w810-h810.square.generated.webp](#file-social-share-cards-generated-ontology-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w900-h472.og.generated.mp4](#file-social-share-cards-generated-ontology-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w900-h473.og.generated.gif](#file-social-share-cards-generated-ontology-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w900-h473.og.generated.png](#file-social-share-cards-generated-ontology-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w900-h473.og.generated.webp](#file-social-share-cards-generated-ontology-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w900-h506.x.generated.gif](#file-social-share-cards-generated-ontology-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w900-h506.x.generated.mp4](#file-social-share-cards-generated-ontology-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w900-h506.x.generated.png](#file-social-share-cards-generated-ontology-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ontology-w900-h506.x.generated.webp](#file-social-share-cards-generated-ontology-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-privacy-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-privacy-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1080-h1080.square.generated.png](#file-social-share-cards-generated-privacy-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-privacy-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1200-h630.og.generated.gif](#file-social-share-cards-generated-privacy-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-privacy-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1200-h630.og.generated.png](#file-social-share-cards-generated-privacy-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1200-h630.og.generated.webp](#file-social-share-cards-generated-privacy-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-privacy-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1200-h675.x.generated.gif](#file-social-share-cards-generated-privacy-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1200-h675.x.generated.png](#file-social-share-cards-generated-privacy-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w1200-h675.x.generated.webp](#file-social-share-cards-generated-privacy-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w270-h270.square.generated.gif](#file-social-share-cards-generated-privacy-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w270-h270.square.generated.mp4](#file-social-share-cards-generated-privacy-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w270-h270.square.generated.png](#file-social-share-cards-generated-privacy-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w270-h270.square.generated.webp](#file-social-share-cards-generated-privacy-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w300-h158.og.generated.gif](#file-social-share-cards-generated-privacy-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w300-h158.og.generated.mp4](#file-social-share-cards-generated-privacy-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w300-h158.og.generated.png](#file-social-share-cards-generated-privacy-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w300-h158.og.generated.webp](#file-social-share-cards-generated-privacy-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w300-h168.x.generated.mp4](#file-social-share-cards-generated-privacy-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w300-h169.x.generated.gif](#file-social-share-cards-generated-privacy-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w300-h169.x.generated.png](#file-social-share-cards-generated-privacy-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w300-h169.x.generated.webp](#file-social-share-cards-generated-privacy-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w540-h540.square.generated.gif](#file-social-share-cards-generated-privacy-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w540-h540.square.generated.mp4](#file-social-share-cards-generated-privacy-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w540-h540.square.generated.png](#file-social-share-cards-generated-privacy-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w540-h540.square.generated.webp](#file-social-share-cards-generated-privacy-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w600-h314.og.generated.mp4](#file-social-share-cards-generated-privacy-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w600-h315.og.generated.gif](#file-social-share-cards-generated-privacy-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w600-h315.og.generated.png](#file-social-share-cards-generated-privacy-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w600-h315.og.generated.webp](#file-social-share-cards-generated-privacy-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w600-h338.x.generated.gif](#file-social-share-cards-generated-privacy-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w600-h338.x.generated.mp4](#file-social-share-cards-generated-privacy-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w600-h338.x.generated.png](#file-social-share-cards-generated-privacy-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w600-h338.x.generated.webp](#file-social-share-cards-generated-privacy-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w810-h810.square.generated.gif](#file-social-share-cards-generated-privacy-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w810-h810.square.generated.mp4](#file-social-share-cards-generated-privacy-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w810-h810.square.generated.png](#file-social-share-cards-generated-privacy-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w810-h810.square.generated.webp](#file-social-share-cards-generated-privacy-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w900-h472.og.generated.mp4](#file-social-share-cards-generated-privacy-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w900-h473.og.generated.gif](#file-social-share-cards-generated-privacy-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w900-h473.og.generated.png](#file-social-share-cards-generated-privacy-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w900-h473.og.generated.webp](#file-social-share-cards-generated-privacy-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w900-h506.x.generated.gif](#file-social-share-cards-generated-privacy-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w900-h506.x.generated.mp4](#file-social-share-cards-generated-privacy-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w900-h506.x.generated.png](#file-social-share-cards-generated-privacy-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[privacy-w900-h506.x.generated.webp](#file-social-share-cards-generated-privacy-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-search-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-search-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1080-h1080.square.generated.png](#file-social-share-cards-generated-search-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-search-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1200-h630.og.generated.gif](#file-social-share-cards-generated-search-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-search-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1200-h630.og.generated.png](#file-social-share-cards-generated-search-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1200-h630.og.generated.webp](#file-social-share-cards-generated-search-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-search-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1200-h675.x.generated.gif](#file-social-share-cards-generated-search-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1200-h675.x.generated.png](#file-social-share-cards-generated-search-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w1200-h675.x.generated.webp](#file-social-share-cards-generated-search-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w270-h270.square.generated.gif](#file-social-share-cards-generated-search-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w270-h270.square.generated.mp4](#file-social-share-cards-generated-search-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w270-h270.square.generated.png](#file-social-share-cards-generated-search-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w270-h270.square.generated.webp](#file-social-share-cards-generated-search-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w300-h158.og.generated.gif](#file-social-share-cards-generated-search-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w300-h158.og.generated.mp4](#file-social-share-cards-generated-search-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w300-h158.og.generated.png](#file-social-share-cards-generated-search-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w300-h158.og.generated.webp](#file-social-share-cards-generated-search-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w300-h168.x.generated.mp4](#file-social-share-cards-generated-search-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w300-h169.x.generated.gif](#file-social-share-cards-generated-search-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w300-h169.x.generated.png](#file-social-share-cards-generated-search-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w300-h169.x.generated.webp](#file-social-share-cards-generated-search-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w540-h540.square.generated.gif](#file-social-share-cards-generated-search-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w540-h540.square.generated.mp4](#file-social-share-cards-generated-search-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w540-h540.square.generated.png](#file-social-share-cards-generated-search-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w540-h540.square.generated.webp](#file-social-share-cards-generated-search-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w600-h314.og.generated.mp4](#file-social-share-cards-generated-search-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w600-h315.og.generated.gif](#file-social-share-cards-generated-search-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w600-h315.og.generated.png](#file-social-share-cards-generated-search-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w600-h315.og.generated.webp](#file-social-share-cards-generated-search-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w600-h338.x.generated.gif](#file-social-share-cards-generated-search-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w600-h338.x.generated.mp4](#file-social-share-cards-generated-search-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w600-h338.x.generated.png](#file-social-share-cards-generated-search-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w600-h338.x.generated.webp](#file-social-share-cards-generated-search-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w810-h810.square.generated.gif](#file-social-share-cards-generated-search-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w810-h810.square.generated.mp4](#file-social-share-cards-generated-search-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w810-h810.square.generated.png](#file-social-share-cards-generated-search-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w810-h810.square.generated.webp](#file-social-share-cards-generated-search-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w900-h472.og.generated.mp4](#file-social-share-cards-generated-search-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w900-h473.og.generated.gif](#file-social-share-cards-generated-search-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w900-h473.og.generated.png](#file-social-share-cards-generated-search-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w900-h473.og.generated.webp](#file-social-share-cards-generated-search-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w900-h506.x.generated.gif](#file-social-share-cards-generated-search-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w900-h506.x.generated.mp4](#file-social-share-cards-generated-search-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w900-h506.x.generated.png](#file-social-share-cards-generated-search-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[search-w900-h506.x.generated.webp](#file-social-share-cards-generated-search-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1080-h1080.square.generated.gif](#file-social-share-cards-generated-terms-w1080-h1080-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1080-h1080.square.generated.mp4](#file-social-share-cards-generated-terms-w1080-h1080-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1080-h1080.square.generated.png](#file-social-share-cards-generated-terms-w1080-h1080-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1080-h1080.square.generated.webp](#file-social-share-cards-generated-terms-w1080-h1080-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1200-h630.og.generated.gif](#file-social-share-cards-generated-terms-w1200-h630-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1200-h630.og.generated.mp4](#file-social-share-cards-generated-terms-w1200-h630-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1200-h630.og.generated.png](#file-social-share-cards-generated-terms-w1200-h630-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1200-h630.og.generated.webp](#file-social-share-cards-generated-terms-w1200-h630-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1200-h674.x.generated.mp4](#file-social-share-cards-generated-terms-w1200-h674-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1200-h675.x.generated.gif](#file-social-share-cards-generated-terms-w1200-h675-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1200-h675.x.generated.png](#file-social-share-cards-generated-terms-w1200-h675-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w1200-h675.x.generated.webp](#file-social-share-cards-generated-terms-w1200-h675-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w270-h270.square.generated.gif](#file-social-share-cards-generated-terms-w270-h270-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w270-h270.square.generated.mp4](#file-social-share-cards-generated-terms-w270-h270-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w270-h270.square.generated.png](#file-social-share-cards-generated-terms-w270-h270-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w270-h270.square.generated.webp](#file-social-share-cards-generated-terms-w270-h270-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w300-h158.og.generated.gif](#file-social-share-cards-generated-terms-w300-h158-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w300-h158.og.generated.mp4](#file-social-share-cards-generated-terms-w300-h158-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w300-h158.og.generated.png](#file-social-share-cards-generated-terms-w300-h158-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w300-h158.og.generated.webp](#file-social-share-cards-generated-terms-w300-h158-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w300-h168.x.generated.mp4](#file-social-share-cards-generated-terms-w300-h168-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w300-h169.x.generated.gif](#file-social-share-cards-generated-terms-w300-h169-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w300-h169.x.generated.png](#file-social-share-cards-generated-terms-w300-h169-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w300-h169.x.generated.webp](#file-social-share-cards-generated-terms-w300-h169-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w540-h540.square.generated.gif](#file-social-share-cards-generated-terms-w540-h540-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w540-h540.square.generated.mp4](#file-social-share-cards-generated-terms-w540-h540-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w540-h540.square.generated.png](#file-social-share-cards-generated-terms-w540-h540-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w540-h540.square.generated.webp](#file-social-share-cards-generated-terms-w540-h540-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w600-h314.og.generated.mp4](#file-social-share-cards-generated-terms-w600-h314-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w600-h315.og.generated.gif](#file-social-share-cards-generated-terms-w600-h315-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w600-h315.og.generated.png](#file-social-share-cards-generated-terms-w600-h315-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w600-h315.og.generated.webp](#file-social-share-cards-generated-terms-w600-h315-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w600-h338.x.generated.gif](#file-social-share-cards-generated-terms-w600-h338-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w600-h338.x.generated.mp4](#file-social-share-cards-generated-terms-w600-h338-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w600-h338.x.generated.png](#file-social-share-cards-generated-terms-w600-h338-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w600-h338.x.generated.webp](#file-social-share-cards-generated-terms-w600-h338-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w810-h810.square.generated.gif](#file-social-share-cards-generated-terms-w810-h810-square-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w810-h810.square.generated.mp4](#file-social-share-cards-generated-terms-w810-h810-square-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w810-h810.square.generated.png](#file-social-share-cards-generated-terms-w810-h810-square-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w810-h810.square.generated.webp](#file-social-share-cards-generated-terms-w810-h810-square-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w900-h472.og.generated.mp4](#file-social-share-cards-generated-terms-w900-h472-og-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w900-h473.og.generated.gif](#file-social-share-cards-generated-terms-w900-h473-og-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w900-h473.og.generated.png](#file-social-share-cards-generated-terms-w900-h473-og-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w900-h473.og.generated.webp](#file-social-share-cards-generated-terms-w900-h473-og-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w900-h506.x.generated.gif](#file-social-share-cards-generated-terms-w900-h506-x-generated-gif)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w900-h506.x.generated.mp4](#file-social-share-cards-generated-terms-w900-h506-x-generated-mp4)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w900-h506.x.generated.png](#file-social-share-cards-generated-terms-w900-h506-x-generated-png)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[terms-w900-h506.x.generated.webp](#file-social-share-cards-generated-terms-w900-h506-x-generated-webp)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 17802939

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 480127

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 321090

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1037180

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 17185614

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 394503

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 349395

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1164420

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 415529

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 17479631

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 352126

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1152780

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1217973

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 55816

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 40050

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 196748

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 921807

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 44537

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 35447

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 161344

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 48337

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1007355

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 35998

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 159382

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4955928

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 154602

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 146312

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 440726

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 127665

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3211260

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 133214

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 376492

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3533645

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 139472

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 142551

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 375210

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 11744386

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 296854

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 289190

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 745860

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 242758

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 7892390

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 285007

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 752160

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8925423

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 251973

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 283865

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## anatomy-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 747586

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 19611426

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 487557

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 316904

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1214300

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 15556306

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 392993

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 324359

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1260450

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 411683

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16070474

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 326967

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1272006

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1435865

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 58094

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 42949

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 202970

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1015582

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 45078

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 37655

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 173688

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 48839

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 960086

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 38158

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 172004

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 5087336

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 161733

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 149343

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 471698

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 130207

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3729591

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 131437

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 405486

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3659424

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 140970

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 140543

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 416820

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 11763443

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 305754

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 299797

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 845234

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 241495

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8596055

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 282154

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 792972

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8834278

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 251592

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 280860

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## architecture-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 790318

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 18626878

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 488615

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 352758

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1299332

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 17068319

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 407756

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 358356

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1380070

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 428263

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 18633879

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 362149

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1401308

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1510812

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 58802

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 45295

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 216880

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1060072

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 45949

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 39794

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 180700

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 49828

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1081950

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 40256

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 180444

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 5291601

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 161088

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 161396

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 506318

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 131994

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3511225

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 141896

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 430432

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3990096

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 141014

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 149559

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 443790

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 11155753

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 307132

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 322773

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 930764

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 249384

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8537947

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 306491

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 862084

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 9292025

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 258728

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 306257

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## faq-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 863308

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 14638492

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 521905

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 178937

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 785154

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 9878188

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 350994

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 140778

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 468194

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 369535

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 10607063

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 142073

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 484222

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1650098

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 53718

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 41744

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 130104

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1114457

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 40958

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 32973

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 74824

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 42479

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1232178

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 33032

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 75188

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4977827

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 165466

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 100802

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 326182

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 117348

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3569296

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 81290

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 211568

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3663875

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 126620

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 80983

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 219906

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 10400905

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 331336

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 176197

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 571818

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 227641

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 7502319

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 142727

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 367788

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 7142150

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 237159

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 143604

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## grammar-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 372586

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 22487327

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 410116

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 259915

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 372950

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 18804405

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 323644

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 278402

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 400728

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 343562

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 19284032

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 279958

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 393332

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1390459

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 45424

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 31820

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 109172

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1011260

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 35948

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 30417

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 104428

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 38029

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1031570

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 30491

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 104354

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4941137

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 127045

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 122897

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 190474

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 104679

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3638100

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 114408

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 183990

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3996675

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 115248

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 122996

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 191916

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 11659398

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 245774

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 237088

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 301700

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 203180

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8970748

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 241349

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 293590

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 9987998

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 208914

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 240302

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## home-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 294188

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 19322585

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 453790

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 318705

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1080856

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 14100336

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 374504

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 334749

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1162392

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 390185

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16548690

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 338263

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1153912

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1321810

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 55767

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 42300

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 192676

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 960922

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 43383

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 37208

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 161042

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 46944

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1059415

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 37811

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 159154

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4217941

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 152182

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 155310

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 444832

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 123654

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3332752

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 132524

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 373888

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3734045

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 133791

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 142979

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 375906

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 12356724

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 280636

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 300345

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 767916

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 230967

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8335194

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 280843

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 726092

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 9897959

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 238610

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 279432

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## information-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 726008

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 20325042

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 462778

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 328568

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1007058

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 15716932

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 391127

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 334680

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1107360

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 411090

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16921198

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 342013

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1097100

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1379231

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 55287

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 40764

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 193578

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 925804

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 44714

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 36981

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 159382

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 47626

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 984088

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 37709

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 163112

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4647160

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 149980

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 149759

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 433384

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 127770

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3254512

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 133815

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 361826

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3396926

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 138287

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 142882

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 362846

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 10968652

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 285812

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 291899

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 760584

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 242322

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8846557

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 280802

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 687010

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8462247

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 250067

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 279422

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## license-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 689954

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 17332188

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 503303

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 359238

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1328284

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 17005228

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 408791

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 354224

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1363450

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 423303

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 18116478

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 361190

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1373252

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1332355

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 59299

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 48192

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 208956

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1045616

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 45554

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 41306

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 177980

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 49857

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 997037

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 41839

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 172520

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4652408

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 164896

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 167589

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 510006

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 130488

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3601254

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 145330

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 416092

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3912500

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 141301

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 153875

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 431844

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 11424426

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 314076

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 330356

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 902624

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 245763

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8939555

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 306983

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 839018

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8694914

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 255444

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 305733

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## methodology-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 839188

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 20116649

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 458778

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 340554

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1105644

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 15596946

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 384950

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 348782

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1220048

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 406140

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 18212274

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 353991

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1221786

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1310946

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 55548

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 39888

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 195208

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1053563

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 44324

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 36313

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 160446

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 47673

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1130292

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 36978

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 157610

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4362858

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 152871

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 147469

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 445432

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 124513

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3725479

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 131919

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 380768

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4135095

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 135179

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 140301

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 388190

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 10723129

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 286416

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 288981

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 796058

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 233492

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 9039382

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 279861

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 760996

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 9646120

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 242545

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 278502

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## ontology-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 770808

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 18428544

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 477646

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 345959

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1224530

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 17566125

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 399658

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 360470

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1291164

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 417081

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 18489619

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 361921

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1297744

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1383150

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 56355

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 42382

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 203138

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1029174

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 44983

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 38836

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 167636

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 48519

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1133392

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 38862

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 165910

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4520098

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 155055

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 158733

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 477536

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 127298

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3553149

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 140038

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 406332

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3836134

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 139456

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 149305

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 413600

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 10034354

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 294626

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 319631

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 853396

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 245627

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8365314

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 302048

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 801532

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8846208

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 254125

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 304103

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## privacy-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 813342

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 17546851

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 484609

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 318220

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 966554

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 14912058

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 408430

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 335812

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1103632

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 424625

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 14281840

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 338317

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1104156

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1452411

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 56429

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 38295

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 184810

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 915308

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 45361

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 35006

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 154198

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 48614

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1045170

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 35515

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 152166

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 5043485

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 155441

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 143676

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 407830

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 131697

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3591539

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 131279

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 348546

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3323667

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 142302

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 138258

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 339736

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 10755152

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 300254

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 282682

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 683628

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 251814

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8611071

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 284980

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 658872

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8157638

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 261943

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 282077

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## search-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 661504

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1080-h1080.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 21318513

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1080-h1080.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 477631

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1080-h1080.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 341524

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1080-h1080.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1168186

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1200-h630.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 15766814

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1200-h630.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 397347

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1200-h630.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 340719

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1200-h630.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1278318

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1200-h674.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 409975

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1200-h675.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 15416709

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1200-h675.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 347528

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w1200-h675.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1275478

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w270-h270.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1476512

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w270-h270.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 56479

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w270-h270.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 41145

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w270-h270.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 202614

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w300-h158.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1059708

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w300-h158.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 44679

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w300-h158.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 38059

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w300-h158.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 161260

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w300-h168.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 47579

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w300-h169.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1070468

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w300-h169.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 38174

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w300-h169.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 159750

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w540-h540.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4785473

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w540-h540.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 156273

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w540-h540.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 152528

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w540-h540.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 459542

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w600-h314.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 127078

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w600-h315.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3836052

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w600-h315.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 137235

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w600-h315.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 398328

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w600-h338.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 4079315

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w600-h338.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 138631

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w600-h338.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 144921

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w600-h338.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 399240

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w810-h810.square.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 12155410

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w810-h810.square.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 295628

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w810-h810.square.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 301139

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w810-h810.square.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 817160

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w900-h472.og.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 242613

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w900-h473.og.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8714944

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w900-h473.og.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 291075

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w900-h473.og.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 787832

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w900-h506.x.generated.gif

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 9772558

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w900-h506.x.generated.mp4

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 252446

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w900-h506.x.generated.png

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 290519

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards) [generated](#folder-social-share-cards-generated)

## terms-w900-h506.x.generated.webp

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 788340

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [cards](#folder-social-share-cards)

## grammar

A **subject** holding **3** files, **66** lines of code, **0** definitions and **0** call edges.

### Stats

Files 3

Lines of code 66

Blank lines 2

Bytes 2769

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-grammar-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **45** lines of code, **0** definitions and **0** call edges.

[shaders](#folder-social-share-cards-grammar-shaders)

A **concern** on the **product** layer holding **1** file, **18** lines of code, **0** definitions and **0** call edges.

[styles](#folder-social-share-cards-grammar-styles)

A **concern** on the **product** layer holding **1** file, **3** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [grammar](#folder-social-share-cards-grammar)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **45** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 45

Blank lines 1

Bytes 1684

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[grammar.plugin.ts](#file-social-share-cards-grammar-plugins-grammar-plugin-ts)

- Subject: grammar
- Concern: plugin
- Layer: infrastructure
- 45 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [grammar](#folder-social-share-cards-grammar) [plugins](#folder-social-share-cards-grammar-plugins)

## grammar.plugin.ts

- Subject: grammar
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 45

Blank lines 1

Bytes 1684

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 84 steps

### Syntax kinds

identifier 33

property_identifier 26

pair 22

string 17

string_fragment 17

import_specifier 13

import_statement 11

import_clause 11

### Once only

program 1

expression_statement 1

array 1

true 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.690c325a618b337555dfd76fc16e45d5f0b5fb274ddf30924a6f713c15a2b711.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards) [grammar](#folder-social-share-cards-grammar)

## shaders

A **concern** on the **product** layer holding **1** file, **18** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 18

Blank lines 1

Bytes 1026

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[grammar.shader.wgsl](#file-social-share-cards-grammar-shaders-grammar-shader-wgsl)

- Subject: grammar
- Concern: shader
- Layer: product
- 18 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [grammar](#folder-social-share-cards-grammar) [shaders](#folder-social-share-cards-grammar-shaders)

## grammar.shader.wgsl

- Subject: grammar
- Concern: shader
- Layer: product

### Stats

Files 1

Lines of code 18

Blank lines 1

Bytes 1026

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.783f825528c7bf7b1259943cd695b2f652c4b4dac477ebcf36d4b8ba5ac6abe3.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards) [grammar](#folder-social-share-cards-grammar)

## styles

A **concern** on the **product** layer holding **1** file, **3** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 3

Blank lines 0

Bytes 59

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[grammar.style.css](#file-social-share-cards-grammar-styles-grammar-style-css)

- Subject: grammar
- Concern: style
- Layer: product
- 3 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [grammar](#folder-social-share-cards-grammar) [styles](#folder-social-share-cards-grammar-styles)

## grammar.style.css

- Subject: grammar
- Concern: style
- Layer: product

### Stats

Files 1

Lines of code 3

Blank lines 0

Bytes 59

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.02e64f26f449207eaf3b032461067e53b1e8d1e49cabc1b385d6b47bcda33baf.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## home

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 323

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-home-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [home](#folder-social-share-cards-home)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 323

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[home.plugin.ts](#file-social-share-cards-home-plugins-home-plugin-ts)

- Subject: home
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [home](#folder-social-share-cards-home) [plugins](#folder-social-share-cards-home-plugins)

## home.plugin.ts

- Subject: home
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 323

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a71d57fa5f4fd0585a22b32e6c51230f9f83033975f2e830b1ee37de68ec41e6.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## information

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 351

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-information-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [information](#folder-social-share-cards-information)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 351

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[information.plugin.ts](#file-social-share-cards-information-plugins-information-plugin-ts)

- Subject: information
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [information](#folder-social-share-cards-information) [plugins](#folder-social-share-cards-information-plugins)

## information.plugin.ts

- Subject: information
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 351

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.97a9587750a7a2e6a84773f372382271788b937e9519ce40db301ea1a3897f37.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## license

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 335

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-license-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [license](#folder-social-share-cards-license)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 335

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[license.plugin.ts](#file-social-share-cards-license-plugins-license-plugin-ts)

- Subject: license
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [license](#folder-social-share-cards-license) [plugins](#folder-social-share-cards-license-plugins)

## license.plugin.ts

- Subject: license
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 335

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e7d1b1f9a82ae35a1599ea0cf93ac39e1683f0693c2665b542f60a7fff0b9498.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## methodology

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 351

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-methodology-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [methodology](#folder-social-share-cards-methodology)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 351

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[methodology.plugin.ts](#file-social-share-cards-methodology-plugins-methodology-plugin-ts)

- Subject: methodology
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [methodology](#folder-social-share-cards-methodology) [plugins](#folder-social-share-cards-methodology-plugins)

## methodology.plugin.ts

- Subject: methodology
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 351

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c43d3e3c9ec6f3422ac24ae29fcd81f6305e78c04574a9608e2c0a469f66c1f7.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## ontology

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 339

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-ontology-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [ontology](#folder-social-share-cards-ontology)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 339

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[ontology.plugin.ts](#file-social-share-cards-ontology-plugins-ontology-plugin-ts)

- Subject: ontology
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [ontology](#folder-social-share-cards-ontology) [plugins](#folder-social-share-cards-ontology-plugins)

## ontology.plugin.ts

- Subject: ontology
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 339

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7f8e980f8c2cdf345dff946b0158dcf33370fd8628f7db07928a91f3c0103f7f.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## privacy

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 335

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-privacy-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [privacy](#folder-social-share-cards-privacy)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 335

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[privacy.plugin.ts](#file-social-share-cards-privacy-plugins-privacy-plugin-ts)

- Subject: privacy
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [privacy](#folder-social-share-cards-privacy) [plugins](#folder-social-share-cards-privacy-plugins)

## privacy.plugin.ts

- Subject: privacy
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 335

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c83f080188759cb8b816d2e9774797239abd3c5fbbb0e08cb33d795315025c8b.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## search

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 331

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-search-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [search](#folder-social-share-cards-search)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 331

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[search.plugin.ts](#file-social-share-cards-search-plugins-search-plugin-ts)

- Subject: search
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [search](#folder-social-share-cards-search) [plugins](#folder-social-share-cards-search-plugins)

## search.plugin.ts

- Subject: search
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 331

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0f18f881495996bc0380a3856e570f12667f2003916e00ef621061a3530364f1.generated.txt)

[root](#folder-social-share) [cards](#folder-social-share-cards)

## terms

A **subject** holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 327

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[plugins](#folder-social-share-cards-terms-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

[root](#folder-social-share) [cards](#folder-social-share-cards) [terms](#folder-social-share-cards-terms)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 327

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[terms.plugin.ts](#file-social-share-cards-terms-plugins-terms-plugin-ts)

- Subject: terms
- Concern: plugin
- Layer: infrastructure
- 5 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [cards](#folder-social-share-cards) [terms](#folder-social-share-cards-terms) [plugins](#folder-social-share-cards-terms-plugins)

## terms.plugin.ts

- Subject: terms
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 327

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

property_identifier 3

### Once only

program 1

expression_statement 1

object 1

member_expression 1

meta_property 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.420726ba9bebfd532a5df551c466db9183a86cfcffe403f056cdd179b3955e46.generated.txt)

[root](#folder-social-share)

## configuration

A **container** holding **7** files, **384** lines of code, **168** definitions and **0** call edges.

### Stats

Files 7

Lines of code 384

Blank lines 165

Bytes 17250

Definitions 168

Exported 168

Callable 1

Call edges 0

isolated flow 167

leaf flow 1

Findings no anomalies

the folder's walk 661 steps

### Folders

[configs](#folder-social-share-configuration-configs)

A **concern** on the **infrastructure** layer holding **1** file, **19** lines of code, **13** definitions and **0** call edges.

[constants](#folder-social-share-configuration-constants)

A **concern** on the **infrastructure** layer holding **1** file, **70** lines of code, **63** definitions and **0** call edges.

[data](#folder-social-share-configuration-data)

A **concern** on the **domain** layer holding **3** files, **63** lines of code, **18** definitions and **0** call edges.

[generated](#folder-social-share-configuration-generated)

A **subject** holding **1** file, **143** lines of code, **0** definitions and **0** call edges.

[strings](#folder-social-share-configuration-strings)

A **concern** on the **product** layer holding **1** file, **89** lines of code, **74** definitions and **0** call edges.

[root](#folder-social-share) [configuration](#folder-social-share-configuration)

## configs

A **concern** on the **infrastructure** layer holding **1** file, **19** lines of code, **13** definitions and **0** call edges.

### Stats

Files 1

Lines of code 19

Blank lines 13

Bytes 874

Definitions 13

Exported 13

Callable 0

Call edges 0

isolated flow 13

Findings no anomalies

### Files

[card.config.ts](#file-social-share-configuration-configs-card-config-ts)

- Subject: card
- Concern: config
- Layer: infrastructure
- 19 lines of code
- 13 definitions
- 0 call edges

[root](#folder-social-share) [configuration](#folder-social-share-configuration) [configs](#folder-social-share-configuration-configs)

## card.config.ts

- Subject: card
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 19

Blank lines 13

Bytes 874

Definitions 13

Exported 13

Callable 0

Call edges 0

isolated flow 13

Findings no anomalies

PROFILES:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHARE_PROFILE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_TIMELINE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GIF_DITHER:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GIF_PALETTE_STATS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GIF_COLORS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIDEO_CRF:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OUTPUT_FRAME_MS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OUTPUT_RATE:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OUTPUT_SCALES:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHARE_SCALE:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHARE_BYTE_LIMIT:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WEBP_QUALITY:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 62 steps

### Syntax kinds

number 21

identifier 18

export_statement 13

lexical_declaration 13

variable_declarator 13

pair 13

property_identifier 13

string 8

### Once only

program 1

true 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2e0671c705dac8b90ec08e1ac82e6b5aaa564f31d56e09a4fd82312ca4a73956.generated.txt)

[root](#folder-social-share) [configuration](#folder-social-share-configuration)

## constants

A **concern** on the **infrastructure** layer holding **1** file, **70** lines of code, **63** definitions and **0** call edges.

### Stats

Files 1

Lines of code 70

Blank lines 62

Bytes 3011

Definitions 63

Exported 63

Callable 0

Call edges 0

isolated flow 63

Findings no anomalies

### Files

[card.constants.ts](#file-social-share-configuration-constants-card-constants-ts)

- Subject: card
- Concern: constants
- Layer: infrastructure
- 70 lines of code
- 63 definitions
- 0 call edges

[root](#folder-social-share) [configuration](#folder-social-share-configuration) [constants](#folder-social-share-configuration-constants)

## card.constants.ts

- Subject: card
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 70

Blank lines 62

Bytes 3011

Definitions 63

Exported 63

Callable 0

Call edges 0

isolated flow 63

Findings no anomalies

MIN_FRAMES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAX_FRAMES:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_FPS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAX_FPS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNIFORM_SLOTS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MILLISECONDS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHADER_ENTRY:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHADER_TIME_FIELD:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEAM_TOLERANCE:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEAM_VELOCITY_RATIO:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WIDE_RATIO:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_ALIGN:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MONO_ADVANCE:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ADDRESS_ADVANCE:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARD_CLASS_PREFIX:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARD_CLASS:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LAYER_CLASS:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_ID:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRID_CLASS:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TILE_CLASS:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CAPTION_CLASS:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FINDINGS_CLASS:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAME_CLASS:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADER_CLASS:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KICKER_CLASS:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADING_CLASS:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPREAD_CLASS:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPREAD_TITLE_CLASS:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPREAD_META_CLASS:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPREAD_ROW_CLASS:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RENDER_HOOK:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

READY_FLAG:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ERROR_FLAG:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STEP_FLAG:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_STEPS:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARD_PARAMETER:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROFILE_PARAMETER:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILE_SEPARATOR:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WIDTH_MARK:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEIGHT_MARK:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_MARK:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STILL_EXTENSION:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANIMATION_EXTENSION:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOTION_EXTENSION:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIDEO_EXTENSION:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HASH_ALGORITHM:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FFMPEG_BINARY:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAME_PREFIX:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAME_DIGITS:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAME_EXTENSION:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIDEO_FILE:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORK_FOLDER:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCK_FILE:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARD_OPTION:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GPU_OPTION:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORCE_OPTION:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_SHEETS:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOCIAL_COMMAND:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_MODE:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VALIDATION_COMMAND:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FINDING_INDENT:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLUGIN_FOLDER:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLUGIN_SUFFIX:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 192 steps

### Syntax kinds

export_statement 63

lexical_declaration 63

variable_declarator 63

identifier 63

string 58

string_fragment 58

number 12

pair 3

### Once only

program 1

as_expression 1

object 1

type_annotation 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.569c2f3feb3e5facce7c4755acb5bcb5b8509d868623cce96c8688f8649bd895.generated.txt)

[root](#folder-social-share) [configuration](#folder-social-share-configuration)

## data

A **concern** on the **domain** layer holding **3** files, **63** lines of code, **18** definitions and **0** call edges.

### Stats

Files 3

Lines of code 63

Blank lines 17

Bytes 2737

Definitions 18

Exported 18

Callable 0

Call edges 0

isolated flow 18

Findings no anomalies

### Files

[grammar.data.ts](#file-social-share-configuration-data-grammar-data-ts)

- Subject: grammar
- Concern: data
- Layer: domain
- 4 lines of code
- 4 definitions
- 0 call edges

[page.data.ts](#file-social-share-configuration-data-page-data-ts)

- Subject: page
- Concern: data
- Layer: domain
- 52 lines of code
- 11 definitions
- 0 call edges

[site.data.ts](#file-social-share-configuration-data-site-data-ts)

- Subject: site
- Concern: data
- Layer: domain
- 7 lines of code
- 3 definitions
- 0 call edges

[root](#folder-social-share) [configuration](#folder-social-share-configuration) [data](#folder-social-share-configuration-data)

## grammar.data.ts

- Subject: grammar
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 4

Blank lines 3

Bytes 159

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

GRAMMAR_GLOW:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAMMAR_GLOW_SWING:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAMMAR_EMBLEM_FLOAT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAMMAR_EMBLEM_SCALE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 12 steps

### Syntax kinds

export_statement 4

lexical_declaration 4

variable_declarator 4

identifier 4

number 4

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.05b05a2d870167de5ea65bcc818c68bc169d8a102c997f461b6fefad2eb4204f.generated.txt)

[root](#folder-social-share) [configuration](#folder-social-share-configuration) [data](#folder-social-share-configuration-data)

## page.data.ts

- Subject: page
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 52

Blank lines 11

Bytes 2087

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

PAGE_TIMELINE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_LAYOUT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_COLUMN:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_GLOW_BASE:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_GLOW_OPACITY:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_GLOW_SWING:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_SHIMMER_SPAN:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_POOL_REACH:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_POOL_SIZE:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_POOL_ORIGINS:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_POOL_OPACITY:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 142 steps

### Syntax kinds

pair 92

property_identifier 92

number 74

object 23

identifier 16

string 13

string_fragment 13

export_statement 11

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

true 1

parenthesized_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3493da099a2ef5241752649fc0841ef0c659f25dba2323208b45ce5b2d645469.generated.txt)

[root](#folder-social-share) [configuration](#folder-social-share-configuration) [data](#folder-social-share-configuration-data)

## site.data.ts

- Subject: site
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 7

Blank lines 3

Bytes 491

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

SITE_HOST:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_BYLINE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_MARKS:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 25 steps

### Syntax kinds

identifier 13

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

export_statement 3

### Once only

program 1

member_expression 1

new_expression 1

arguments 1

property_identifier 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9e429c663ebd459158f124f61b933fac8d6272b272c6e870beceb97490fd443b.generated.txt)

[root](#folder-social-share) [configuration](#folder-social-share-configuration)

## generated

A **subject** holding **1** file, **143** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 143

Blank lines 0

Bytes 3567

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[share.generated.json](#file-social-share-configuration-generated-share-generated-json)

- outside the naming grammar
- generated on build
- 143 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [configuration](#folder-social-share-configuration) [generated](#folder-social-share-configuration-generated)

## share.generated.json

- outside the naming grammar
- generated on build

### Stats

Files 1

Lines of code 143

Blank lines 0

Bytes 3567

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-social-share) [configuration](#folder-social-share-configuration)

## strings

A **concern** on the **product** layer holding **1** file, **89** lines of code, **74** definitions and **0** call edges.

### Stats

Files 1

Lines of code 89

Blank lines 73

Bytes 7061

Definitions 74

Exported 74

Callable 1

Call edges 0

isolated flow 73

leaf flow 1

Findings no anomalies

### Files

[card.strings.ts](#file-social-share-configuration-strings-card-strings-ts)

- Subject: card
- Concern: strings
- Layer: product
- 89 lines of code
- 74 definitions
- 0 call edges

[root](#folder-social-share) [configuration](#folder-social-share-configuration) [strings](#folder-social-share-configuration-strings)

## card.strings.ts

- Subject: card
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 89

Blank lines 73

Bytes 7061

Definitions 74

Exported 74

Callable 1

Call edges 0

isolated flow 73

leaf flow 1

Findings no anomalies

stageUnaddressed:99
**leaf** · `in 1` · `out 0`
calls: none
called by: [listenedPort](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-stage-adapter-ts)

UNKNOWN_PROFILE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_PAGE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DUPLICATE_CARD:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAMES_OUT_OF_RANGE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FPS_OUT_OF_RANGE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEY_FRAME_OUT_OF_RANGE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOT_FINITE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OUTSIDE_CANVAS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPACITY_OUT_OF_RANGE:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STYLE_NOT_ALLOWED:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOO_MANY_UNIFORMS:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHADER_WITHOUT_ENTRY:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_LAYERS:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPRESSION_FAILED:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DUPLICATE_LAYER:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOLDER_MISMATCH:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNREGISTERED_PLUGIN:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_CARDS:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_IMAGE:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STALE_IMAGE:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ORPHAN_IMAGE:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MALFORMED_LEDGER:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRUNED_PREFIX:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STALE_MAP:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARDS_VALID:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPORT_DONE:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_BROWSER:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_DEVTOOLS:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_NOT_READY:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NEEDS_WEBGPU:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FFMPEG_MISSING:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FFMPEG_FAILED:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_SEQUENCE:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANIMATION_FAILED:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOOP_SEAM:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHADER_READS_TIME:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANIMATION_OUT_OF_STEP:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHADER_FAILED:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_LAYER:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_ANCHOR:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_EFFECT:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_CURVE:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_CARD:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_STAGE_PROFILE:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_STAGE:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_FAILED:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAVIGATION_FAILED:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_SCREENSHOT:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHARE_TOO_LARGE:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_SHARE_PROFILE:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_WITHOUT_CARD:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_SHARED:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OFF_TONE:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OFF_BRAND:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ADDRESS_OVERFLOWS:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BYLINE_PREFIX:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RENDERED_PREFIX:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CURRENT_PREFIX:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORCE_FLAG:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MALFORMED_SHARE_MAP:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPORT_RUNNING:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEALING:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_HEADING:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_PAGE_ENTRY:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_COLUMN_ROW:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOCIAL_SUMMARY:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VALIDATION_SUMMARY:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARD_FLAG:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GPU_FLAG:154
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CAPTION_SEPARATOR:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIMENSION_SEPARATOR:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_SEPARATOR:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUBJECT_SEPARATOR:162
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 228 steps

### Syntax kinds

identifier 77

string_fragment 75

export_statement 74

lexical_declaration 74

variable_declarator 74

string 73

type_annotation 2

predefined_type 2

### Once only

program 1

function_expression 1

formal_parameters 1

required_parameter 1

statement_block 1

return_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8f0984a7f8e10528e9fe38680870f7ffc8294c2108d220edc8541d8cb831586f.generated.txt)

[root](#folder-social-share)

## core

A **container** holding **33** files, **2563** lines of code, **528** definitions and **210** call edges.

### Stats

Files 33

Lines of code 2563

Blank lines 266

Bytes 103516

Definitions 528

Exported 240

Callable 200

Call edges 210

isolated flow 365

leaf flow 68

relay flow 56

entry flow 39

Findings no anomalies

### Folders

[adapters](#folder-social-share-core-adapters)

A **concern** on the **infrastructure** layer holding **2** files, **170** lines of code, **30** definitions and **9** call edges.

[converters](#folder-social-share-core-converters)

A **concern** on the **processing** layer holding **3** files, **110** lines of code, **29** definitions and **9** call edges.

[coordinators](#folder-social-share-core-coordinators)

A **concern** on the **application** layer holding **2** files, **250** lines of code, **53** definitions and **24** call edges.

[evaluators](#folder-social-share-core-evaluators)

A **concern** on the **runtime** layer holding **3** files, **260** lines of code, **68** definitions and **37** call edges.

[factories](#folder-social-share-core-factories)

A **concern** on the **infrastructure** layer holding **3** files, **191** lines of code, **23** definitions and **31** call edges.

[ids](#folder-social-share-core-ids)

A **concern** on the **infrastructure** layer holding **1** file, **12** lines of code, **12** definitions and **0** call edges.

[loaders](#folder-social-share-core-loaders)

A **concern** on the **infrastructure** layer holding **1** file, **30** lines of code, **4** definitions and **4** call edges.

[persistence](#folder-social-share-core-persistence)

A **concern** on the **infrastructure** layer holding **2** files, **267** lines of code, **49** definitions and **20** call edges.

[plugins](#folder-social-share-core-plugins)

A **concern** on the **infrastructure** layer holding **1** file, **1** line of code, **0** definitions and **0** call edges.

[probes](#folder-social-share-core-probes)

A **concern** on the **operations** layer holding **1** file, **34** lines of code, **9** definitions and **0** call edges.

[registries](#folder-social-share-core-registries)

A **concern** on the **infrastructure** layer holding **1** file, **19** lines of code, **6** definitions and **0** call edges.

[renderers](#folder-social-share-core-renderers)

A **concern** on the **product** layer holding **4** files, **538** lines of code, **127** definitions and **35** call edges.

[reporters](#folder-social-share-core-reporters)

A **concern** on the **operations** layer holding **1** file, **19** lines of code, **3** definitions and **1** call edge.

[schemas](#folder-social-share-core-schemas)

A **concern** on the **infrastructure** layer holding **1** file, **27** lines of code, **5** definitions and **0** call edges.

[shaders](#folder-social-share-core-shaders)

A **concern** on the **product** layer holding **1** file, **26** lines of code, **0** definitions and **0** call edges.

[styles](#folder-social-share-core-styles)

A **concern** on the **product** layer holding **2** files, **144** lines of code, **0** definitions and **0** call edges.

[timers](#folder-social-share-core-timers)

A **concern** on the **runtime** layer holding **1** file, **105** lines of code, **24** definitions and **3** call edges.

[validators](#folder-social-share-core-validators)

A **concern** on the **processing** layer holding **3** files, **360** lines of code, **86** definitions and **37** call edges.

[root](#folder-social-share) [core](#folder-social-share-core)

## adapters

A **concern** on the **infrastructure** layer holding **2** files, **170** lines of code, **30** definitions and **9** call edges.

### Stats

Files 2

Lines of code 170

Blank lines 12

Bytes 6469

Definitions 30

Exported 13

Callable 9

Call edges 9

isolated flow 21

entry flow 3

leaf flow 3

relay flow 3

Findings no anomalies

the folder's walk 508 steps

### Files

[image.adapter.ts](#file-social-share-core-adapters-image-adapter-ts)

- Subject: image
- Concern: adapter
- Layer: infrastructure
- 108 lines of code
- 17 definitions
- 6 call edges

[stage.adapter.ts](#file-social-share-core-adapters-stage-adapter-ts)

- Subject: stage
- Concern: adapter
- Layer: infrastructure
- 62 lines of code
- 13 definitions
- 3 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [adapters](#folder-social-share-core-adapters)

## image.adapter.ts

- Subject: image
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 108

Blank lines 7

Bytes 3951

Definitions 17

Exported 8

Callable 6

Call edges 6

isolated flow 12

relay flow 3

entry flow 1

leaf flow 1

Findings no anomalies

runFfmpeg:35
**relay** · `in 3` · `out 2`
calls: [fail](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts), [settle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts)
called by: [encodeLoop](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts), [gifFrom](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts), [videoFrom](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts)

videoFrom:78
**relay** · `in 1` · `out 1`
calls: [runFfmpeg](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts)
called by: [captureProfile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

gifFrom:101
**relay** · `in 1` · `out 1`
calls: [runFfmpeg](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts)
called by: [captureProfile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

frameName:51
**leaf** · `in 1` · `out 0`
calls: none
called by: [encodeLoop](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts)

encodeLoop:55
**entry** · `in 0` · `out 2`
calls: [frameName](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts), [runFfmpeg](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts)
called by: none

ENDLESS:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ONCE:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_CODE:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAME_PATTERN:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RATE:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hasCode:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reason:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

video:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

even:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

output:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scale:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

palette:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 325 steps

### Syntax kinds

identifier 166

string_fragment 66

string 42

arguments 37

call_expression 35

import_specifier 23

template_substitution 23

property_identifier 19

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

object_type 1

property_signature 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a9d0074a03773a336d141fee7801e47274d12d7599e0c4049ef890301e0b5ebe.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [adapters](#folder-social-share-core-adapters)

## stage.adapter.ts

- Subject: stage
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 62

Blank lines 5

Bytes 2518

Definitions 13

Exported 5

Callable 3

Call edges 3

isolated flow 9

entry flow 2

leaf flow 2

Findings no anomalies

locationOf:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [openStage](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-stage-adapter-ts)

release:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [openStage](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-stage-adapter-ts)

openStage:31
**entry** · `in 0` · `out 2`
calls: [locationOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-stage-adapter-ts), [release](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-stage-adapter-ts)
called by: none

listenedPort:23
**entry** · `in 0` · `out 1`
calls: [stageUnaddressed](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-configuration-strings-card-strings-ts)
called by: none

LoaderModule:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOOPBACK:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECURE_SCHEME:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PORT_MARK:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_END:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYSTEM_ASSIGNED:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

server:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runner:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 183 steps

### Syntax kinds

identifier 68

property_identifier 29

arguments 20

call_expression 19

string 18

string_fragment 17

pair 17

lexical_declaration 13

### Once only

program 1

interface_declaration 1

interface_body 1

property_signature 1

function_type 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.31c561b3f46f9770d15ff288a03d2bd3f7c00d08f0d58e950f2350615c7aa0bb.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## converters

A **concern** on the **processing** layer holding **3** files, **110** lines of code, **29** definitions and **9** call edges.

### Stats

Files 3

Lines of code 110

Blank lines 16

Bytes 4795

Definitions 29

Exported 17

Callable 15

Call edges 9

isolated flow 16

leaf flow 9

relay flow 3

entry flow 1

Findings no anomalies

the folder's walk 534 steps

### Files

[filename.converter.ts](#file-social-share-core-converters-filename-converter-ts)

- Subject: filename
- Concern: converter
- Layer: processing
- 72 lines of code
- 16 definitions
- 7 call edges

[image.converter.ts](#file-social-share-core-converters-image-converter-ts)

- Subject: image
- Concern: converter
- Layer: processing
- 26 lines of code
- 7 definitions
- 1 call edges

[style.converter.ts](#file-social-share-core-converters-style-converter-ts)

- Subject: style
- Concern: converter
- Layer: processing
- 12 lines of code
- 6 definitions
- 1 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [converters](#folder-social-share-core-converters)

## filename.converter.ts

- Subject: filename
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 72

Blank lines 10

Bytes 3254

Definitions 16

Exported 10

Callable 10

Call edges 7

isolated flow 8

leaf flow 6

entry flow 1

relay flow 1

Findings no anomalies

profilesOf:32
**leaf** · `in 4` · `out 0`
calls: none
called by: [everyJob](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts), [expectedImages](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [outdatedJobs](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [staleEntries](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)

imageFilesOf:56
**relay** · `in 2` · `out 2`
calls: [filesAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [isAnimated](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts)
called by: [expectedImages](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [outdatedJobs](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)

sizeOf:16
**leaf** · `in 2` · `out 0`
calls: none
called by: [shareCandidatesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [shareCandidatesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts)

stemOf:36
**leaf** · `in 2` · `out 0`
calls: none
called by: [shareCandidatesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [shareCandidatesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts)

isAnimated:41
**leaf** · `in 2` · `out 0`
calls: none
called by: [imageFilesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [shareCandidatesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts)

filesAt:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [imageFilesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts)

outputsOf:69
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeImages](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)

shareCandidatesOf:60
**entry** · `in 0` · `out 5`
calls: [isAnimated](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [sizeOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [sizeOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [stemOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [stemOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts)
called by: none

evenSizeOf:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profileOf:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profile:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dimensions:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

size:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stem:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

motion:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[still = "", animation = "", motion = "", video = ""]: 70

**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 354 steps

### Syntax kinds

identifier 167

property_identifier 37

member_expression 33

type_annotation 28

binary_expression 26

required_parameter 25

arguments 25

call_expression 24

### Once only

program 1

undefined 1

throw_statement 1

new_expression 1

spread_element 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.248a7b6507063e3929b01bb799f7fc34da5a91a192765e412a2914ef6851b943.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [converters](#folder-social-share-core-converters)

## image.converter.ts

- Subject: image
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 26

Blank lines 4

Bytes 1112

Definitions 7

Exported 3

Callable 3

Call edges 1

isolated flow 4

leaf flow 2

relay flow 1

Findings no anomalies

stillOf:14
**relay** · `in 1` · `out 1`
calls: [resized](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-image-converter-ts)
called by: [captureProfile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

resized:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [stillOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-image-converter-ts)

motionOf:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [captureProfile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

ENDLESS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ONCE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KERNEL:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scaled:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 126 steps

### Syntax kinds

identifier 45

property_identifier 19

type_identifier 13

call_expression 12

member_expression 12

arguments 12

type_annotation 10

required_parameter 8

### Once only

program 1

readonly_type 1

array_type 1

union_type 1

literal_type 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b2a193228ad6fbc23e3de3fea981d5a5cf228233d60d2a8157d5bcef6b63564f.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [converters](#folder-social-share-core-converters)

## style.converter.ts

- Subject: style
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 12

Blank lines 2

Bytes 429

Definitions 6

Exported 4

Callable 2

Call edges 1

isolated flow 4

leaf flow 1

relay flow 1

Findings no anomalies

propertyOf:7
**relay** · `in 1` · `out 1`
calls: [isUpper](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-style-converter-ts)
called by: [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)

isUpper:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [propertyOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-style-converter-ts)

HYPHEN:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

property:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

letter:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 54 steps

### Syntax kinds

identifier 24

lexical_declaration 6

variable_declarator 6

type_annotation 4

predefined_type 4

call_expression 4

member_expression 4

property_identifier 4

### Once only

program 1

string_fragment 1

export_statement 1

for_statement 1

expression_statement 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.877958402cabc8e42da03d6b9d7bca9b34b5bfbbbf70a848648e5cae1f58fc9a.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## coordinators

A **concern** on the **application** layer holding **2** files, **250** lines of code, **53** definitions and **24** call edges.

### Stats

Files 2

Lines of code 250

Blank lines 15

Bytes 10552

Definitions 53

Exported 18

Callable 15

Call edges 24

isolated flow 39

entry flow 5

relay flow 5

leaf flow 4

Findings no anomalies

the folder's walk 969 steps

### Files

[card.coordinator.ts](#file-social-share-core-coordinators-card-coordinator-ts)

- Subject: card
- Concern: coordinator
- Layer: application
- 186 lines of code
- 39 definitions
- 13 call edges

[export.coordinator.ts](#file-social-share-core-coordinators-export-coordinator-ts)

- Subject: export
- Concern: coordinator
- Layer: application
- 64 lines of code
- 14 definitions
- 11 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [coordinators](#folder-social-share-core-coordinators)

## card.coordinator.ts

- Subject: card
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 186

Blank lines 11

Bytes 7905

Definitions 39

Exported 8

Callable 10

Call edges 13

isolated flow 29

leaf flow 4

relay flow 4

entry flow 2

Findings no anomalies

evaluate:62
**relay** · `in 2` · `out 3`
calls: [describeException](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts), [isRecord](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts), [isRecord](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)
called by: [awaitReady](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts), [captureFrame](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

isRecord:52
**leaf** · `in 2` · `out 0`
calls: none
called by: [evaluate](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts), [evaluate](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

inSequence:42
**relay** · `in 1` · `out 1`
calls: [step](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)
called by: [captureProfile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

awaitReady:74
**relay** · `in 1` · `out 1`
calls: [evaluate](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)
called by: [captureProfile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

captureCards:165
**relay** · `in 1` · `out 1`
calls: [release](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)
called by: [exportCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts)

describeException:56
**leaf** · `in 1` · `out 0`
calls: none
called by: [evaluate](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

step:83
**leaf** · `in 1` · `out 0`
calls: none
called by: [inSequence](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

release:173
**leaf** · `in 1` · `out 0`
calls: none
called by: [captureCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)

captureProfile:103
**entry** · `in 0` · `out 6`
calls: [gifFrom](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts), [videoFrom](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts), [motionOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-image-converter-ts), [stillOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-image-converter-ts), [awaitReady](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts), [inSequence](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)
called by: none

captureFrame:90
**entry** · `in 0` · `out 1`
calls: [evaluate](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts)
called by: none

BROWSER_TIMEOUT_MS:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

READY_POLL_MS:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

READY_ATTEMPTS:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PNG_BASE64:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ exception, text }:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

description:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reply:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ exceptionDetails, result }:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

failure:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shot:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ data }:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

query:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

url:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ errorText }:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

samples:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frames:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hash:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

master:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

size:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

captureAll:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

images:154
**isolated** · `in 0` · `out 0`
calls: none
called by: none

needsGpu:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

binary:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profile:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:175
**isolated** · `in 0` · `out 0`
calls: none
called by: none

endpoint:183
**isolated** · `in 0` · `out 0`
calls: none
called by: none

session:187
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rendered:190
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 705 steps

### Syntax kinds

identifier 315

property_identifier 70

arguments 70

call_expression 61

member_expression 47

string_fragment 46

import_specifier 41

lexical_declaration 40

### Once only

program 1

type_parameters 1

function_type 1

type_predicate_annotation 1

type_predicate 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b637aa1f27f599f300517d1782d98a856c0f3ff976be1e69611b3a57fac06e01.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [coordinators](#folder-social-share-core-coordinators)

## export.coordinator.ts

- Subject: export
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 64

Blank lines 4

Bytes 2647

Definitions 14

Exported 10

Callable 5

Call edges 11

isolated flow 10

entry flow 3

relay flow 1

Findings no anomalies

everyJob:31
**relay** · `in 1` · `out 1`
calls: [profilesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts)
called by: [exportCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts)

exportCards:39
**entry** · `in 0` · `out 6`
calls: [captureCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-card-coordinator-ts), [everyJob](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts), [publishShares](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-export-persistence-ts), [readLedger](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [writeLedger](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [writeShareMap](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)
called by: none

persist:48
**entry** · `in 0` · `out 3`
calls: [readLedger](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [writeImages](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [writeLedger](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)
called by: none

keyOf:35
**entry** · `in 0` · `out 1`
calls: [ledgerKeyOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)
called by: none

scopeOf:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chosen:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

renders:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

location:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ledger:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scoped:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

jobs:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pruned:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rendered:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 264 steps

### Syntax kinds

identifier 121

arguments 30

call_expression 28

property_identifier 23

import_specifier 19

member_expression 18

lexical_declaration 14

variable_declarator 14

### Once only

program 1

union_type 1

literal_type 1

throw_statement 1

export_statement 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.784c1a0f7e4b66e90ecfc1047d13f886d4f5252d3aacd113ba49f44f4bd0579a.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## evaluators

A **concern** on the **runtime** layer holding **3** files, **260** lines of code, **68** definitions and **37** call edges.

### Stats

Files 3

Lines of code 260

Blank lines 37

Bytes 11172

Definitions 68

Exported 42

Callable 33

Call edges 37

isolated flow 39

relay flow 14

leaf flow 11

entry flow 4

Findings no anomalies

the folder's walk 1343 steps

### Files

[card.evaluator.ts](#file-social-share-core-evaluators-card-evaluator-ts)

- Subject: card
- Concern: evaluator
- Layer: runtime
- 99 lines of code
- 15 definitions
- 20 call edges

[card.fragment.evaluator.ts](#file-social-share-core-evaluators-card-fragment-evaluator-ts)

- Subject: card
- Concern: evaluator
- Variant: fragment
- Layer: runtime
- 102 lines of code
- 31 definitions
- 15 call edges

[page.evaluator.ts](#file-social-share-core-evaluators-page-evaluator-ts)

- Subject: page
- Concern: evaluator
- Layer: runtime
- 59 lines of code
- 22 definitions
- 2 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [evaluators](#folder-social-share-core-evaluators)

## card.evaluator.ts

- Subject: card
- Concern: evaluator
- Layer: runtime

### Stats

Files 1

Lines of code 99

Blank lines 12

Bytes 4162

Definitions 15

Exported 6

Callable 10

Call edges 20

relay flow 8

isolated flow 5

leaf flow 2

Findings no anomalies

valueAt:31
**relay** · `in 12` · `out 1`
calls: [isComputed](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: [contentOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [filterOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [placementOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [placementOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [placementOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [placementOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [placementOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [placementOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [placementOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [resolveLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [styleOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [uniformsOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)

resolveCard:99
**relay** · `in 7` · `out 1`
calls: [resolveLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: [hashOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [mountTile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts), [playTile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts), [resolvedFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [overflowsOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-page-validator-ts), [shownContent](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-page-validator-ts), [render](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-stage-entrypoint-ts)

placementOf:40
**relay** · `in 1` · `out 7`
calls: [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: [resolveLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)

resolveLayer:84
**relay** · `in 1` · `out 6`
calls: [contentOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [filterOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [placementOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [styleOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [uniformsOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: [resolveCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)

filterOf:52
**relay** · `in 1` · `out 2`
calls: [filter](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: [resolveLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)

styleOf:64
**relay** · `in 1` · `out 1`
calls: [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: [resolveLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)

contentOf:70
**relay** · `in 1` · `out 1`
calls: [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: [resolveLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)

uniformsOf:80
**relay** · `in 1` · `out 1`
calls: [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: [resolveLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)

isComputed:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [valueAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)

filter:55
**leaf** · `in 1` · `out 0`
calls: none
called by: [filterOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)

FILTER_SEPARATOR:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILTERS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frameContext:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ fps, frames }:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 469 steps

### Syntax kinds

identifier 192

property_identifier 70

member_expression 45

arguments 40

call_expression 38

type_identifier 35

type_annotation 34

required_parameter 34

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

unary_expression 1

object_pattern 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0ab5f5041e968d12b51b6857df9ce212b8642dbd35e4d634c1ad31ceb358ea2d.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [evaluators](#folder-social-share-core-evaluators)

## card.fragment.evaluator.ts

- Subject: card
- Concern: evaluator
- Variant: fragment
- Layer: runtime

### Stats

Files 1

Lines of code 102

Blank lines 19

Bytes 4471

Definitions 31

Exported 21

Callable 18

Call edges 15

isolated flow 17

leaf flow 6

relay flow 6

entry flow 2

Findings no anomalies

slotAt:87
**relay** · `in 7` · `out 1`
calls: [orientationOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: [alignAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [fontAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [grown](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [placeAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [placeAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [placeAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [placeAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)

orientationOf:83
**leaf** · `in 4` · `out 0`
calls: none
called by: [slotAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [columnText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [columnText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [columnText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

placeAt:99
**relay** · `in 2` · `out 6`
calls: [grown](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [slotAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [slotAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [slotAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [slotAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [squareHeight](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: [footerText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [markLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

clamp:33
**leaf** · `in 2` · `out 0`
calls: none
called by: [between](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [ease](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)

squareHeight:95
**leaf** · `in 2` · `out 0`
calls: none
called by: [placeAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [poolLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-field-factory-ts)

fontAt:115
**relay** · `in 1` · `out 2`
calls: [pixels](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [slotAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: [footerText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

between:49
**relay** · `in 1` · `out 1`
calls: [clamp](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: [stagger](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)

grown:104
**relay** · `in 1` · `out 1`
calls: [slotAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: [placeAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)

alignAt:119
**relay** · `in 1` · `out 1`
calls: [slotAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: [footerText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

shape:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [ease](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)

wave:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [breath](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

pixels:66
**leaf** · `in 1` · `out 0`
calls: none
called by: [fontAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)

ease:41
**entry** · `in 0` · `out 2`
calls: [clamp](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [shape](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: none

stagger:57
**entry** · `in 0` · `out 1`
calls: [between](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: none

CUBE:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HALF:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACK:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TURN:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOISE_A:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOISE_B:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOISE_SCALE:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PIXEL_PRECISION:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PIXEL_UNIT:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CURVES:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lerp:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

noise:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pixelValue:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bare:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

percent:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

swing:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 557 steps

### Syntax kinds

identifier 258

binary_expression 68

type_annotation 56

required_parameter 54

property_identifier 41

predefined_type 41

number 36

member_expression 36

### Once only

program 1

if_statement 1

undefined 1

throw_statement 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f2e457d44a63d04eb879f2d1825148b408fff0b0f256040cac8f3d8abdb29ec2.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [evaluators](#folder-social-share-core-evaluators)

## page.evaluator.ts

- Subject: page
- Concern: evaluator
- Layer: runtime

### Stats

Files 1

Lines of code 59

Blank lines 6

Bytes 2539

Definitions 22

Exported 15

Callable 5

Call edges 2

isolated flow 17

leaf flow 3

entry flow 2

Findings no anomalies

pageAddress:6
**leaf** · `in 2` · `out 0`
calls: none
called by: [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [cardPages](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-loaders-card-loader-ts)

wrapCount:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [rowHeight](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-page-evaluator-ts)

rowX:40
**leaf** · `in 1` · `out 0`
calls: none
called by: [columnOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-page-evaluator-ts)

rowHeight:30
**entry** · `in 0` · `out 1`
calls: [wrapCount](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-page-evaluator-ts)
called by: none

columnOf:47
**entry** · `in 0` · `out 1`
calls: [rowX](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-page-evaluator-ts)
called by: none

path:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORD_SEPARATOR:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HALF:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

limit:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

used:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

needed:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

size:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

columns:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

heights:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

gaps:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

top:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

boxes:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

width:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

height:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 317 steps

### Syntax kinds

identifier 144

property_identifier 45

member_expression 43

binary_expression 33

lexical_declaration 22

variable_declarator 22

required_parameter 19

type_annotation 16

### Once only

program 1

for_in_statement 1

else_clause 1

readonly_type 1

array_type 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d03088e50ab5c51c2003ebc0024c35cd3eb9d84cc516aeabc05ebadde149953c.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## factories

A **concern** on the **infrastructure** layer holding **3** files, **191** lines of code, **23** definitions and **31** call edges.

### Stats

Files 3

Lines of code 191

Blank lines 14

Bytes 7450

Definitions 23

Exported 5

Callable 14

Call edges 31

isolated flow 11

relay flow 6

leaf flow 4

entry flow 2

Findings no anomalies

the folder's walk 678 steps

### Files

[card.factory.ts](#file-social-share-core-factories-card-factory-ts)

- Subject: card
- Concern: factory
- Layer: infrastructure
- 14 lines of code
- 1 definitions
- 0 call edges

[field.factory.ts](#file-social-share-core-factories-field-factory-ts)

- Subject: field
- Concern: factory
- Layer: infrastructure
- 30 lines of code
- 6 definitions
- 3 call edges

[page.factory.ts](#file-social-share-core-factories-page-factory-ts)

- Subject: page
- Concern: factory
- Layer: infrastructure
- 147 lines of code
- 16 definitions
- 28 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [factories](#folder-social-share-core-factories)

## card.factory.ts

- Subject: card
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 1

Bytes 546

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

createCard:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [createPageCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

the file's walk 51 steps

### Syntax kinds

identifier 19

property_identifier 18

member_expression 10

pair 8

import_specifier 4

import_statement 2

import_clause 2

named_imports 2

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.995c04541f4eb4605bd5e3235eff20a9279e8360e61bc7be0d7bb7e85acde8fd.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [factories](#folder-social-share-core-factories)

## field.factory.ts

- Subject: field
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 30

Blank lines 3

Bytes 1335

Definitions 6

Exported 2

Callable 3

Call edges 3

isolated flow 3

leaf flow 2

entry flow 1

Findings no anomalies

angle:9
**leaf** · `in 2` · `out 0`
calls: none
called by: [poolLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-field-factory-ts), [poolLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-field-factory-ts)

fieldLayers:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [createPageCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

poolLayer:7
**entry** · `in 0` · `out 3`
calls: [squareHeight](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [angle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-field-factory-ts), [angle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-field-factory-ts)
called by: none

TURN:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

phase:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ground:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 120 steps

### Syntax kinds

identifier 50

property_identifier 24

pair 18

string_fragment 10

binary_expression 10

string 9

number 8

type_annotation 8

### Once only

program 1

tuple_type 1

parenthesized_expression 1

template_string 1

template_substitution 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ca5a9bb9c8b7136e47d25c9e9a549555cc8c866f9b2c3fe578780eacf4038c2f.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [factories](#folder-social-share-core-factories)

## page.factory.ts

- Subject: page
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 147

Blank lines 10

Bytes 5569

Definitions 16

Exported 2

Callable 10

Call edges 28

isolated flow 8

relay flow 6

entry flow 1

leaf flow 1

Findings no anomalies

columnText:93
**relay** · `in 4` · `out 4`
calls: [orientationOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [orientationOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [orientationOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [columnPlacement](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)
called by: [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

box:77
**leaf** · `in 4` · `out 0`
calls: none
called by: [columnPlacement](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [columnPlacement](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [columnPlacement](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [columnPlacement](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

breath:43
**relay** · `in 3` · `out 1`
calls: [wave](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

columnPlacement:76
**relay** · `in 2` · `out 4`
calls: [box](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [box](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [box](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [box](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)
called by: [columnText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

footerText:65
**relay** · `in 2` · `out 3`
calls: [alignAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [fontAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts), [placeAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

identityLayers:119
**relay** · `in 1` · `out 11`
calls: [pageAddress](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-page-evaluator-ts), [breath](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [breath](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [breath](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [columnPlacement](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [columnText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [columnText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [columnText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [columnText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [footerText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [footerText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)
called by: [createPageCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

markLayer:108
**relay** · `in 1` · `out 1`
calls: [placeAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-fragment-evaluator-ts)
called by: [createPageCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)

createPageCard:146
**entry** · `in 0` · `out 4`
calls: [createCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-card-factory-ts), [fieldLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-field-factory-ts), [identityLayers](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts), [markLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-factories-page-factory-ts)
called by: none

QUARTER_TURN:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHEET_SEPARATOR:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entryOf:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entriesOf:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ headline, tagline }:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 507 steps

### Syntax kinds

identifier 217

property_identifier 90

pair 54

string 44

string_fragment 43

arguments 42

call_expression 40

member_expression 36

### Once only

program 1

unary_expression 1

escape_sequence 1

as_expression 1

union_type 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d553c5a8c54c760437ed92f2bfdde542d4aed168a07e3cb7c9aa4f90a9a23351.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## ids

A **concern** on the **infrastructure** layer holding **1** file, **12** lines of code, **12** definitions and **0** call edges.

### Stats

Files 1

Lines of code 12

Blank lines 11

Bytes 487

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

the folder's walk 36 steps

### Files

[card.ids.ts](#file-social-share-core-ids-card-ids-ts)

- Subject: card
- Concern: ids
- Layer: infrastructure
- 12 lines of code
- 12 definitions
- 0 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [ids](#folder-social-share-core-ids)

## card.ids.ts

- Subject: card
- Concern: ids
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 11

Bytes 487

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

HOME_CARD:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAMMAR_CARD:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

METHODOLOGY_CARD:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCHITECTURE_CARD:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ONTOLOGY_CARD:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANATOMY_CARD:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAQ_CARD:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LICENSE_CARD:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INFORMATION_CARD:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TERMS_CARD:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRIVACY_CARD:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEARCH_CARD:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 36 steps

### Syntax kinds

export_statement 12

lexical_declaration 12

variable_declarator 12

identifier 12

string 12

string_fragment 12

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.956a82d9e6d3a2ecb55e7e25b5074e0e100322dc33b32d9d7fe7d8f80ab30ef0.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## loaders

A **concern** on the **infrastructure** layer holding **1** file, **30** lines of code, **4** definitions and **4** call edges.

### Stats

Files 1

Lines of code 30

Blank lines 4

Bytes 1218

Definitions 4

Exported 3

Callable 2

Call edges 4

isolated flow 2

entry flow 1

relay flow 1

Findings no anomalies

the folder's walk 85 steps

### Files

[card.loader.ts](#file-social-share-core-loaders-card-loader-ts)

- Subject: card
- Concern: loader
- Layer: infrastructure
- 30 lines of code
- 4 definitions
- 4 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [loaders](#folder-social-share-core-loaders)

## card.loader.ts

- Subject: card
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 30

Blank lines 4

Bytes 1218

Definitions 4

Exported 3

Callable 2

Call edges 4

isolated flow 2

entry flow 1

relay flow 1

Findings no anomalies

cardPages:14
**relay** · `in 1` · `out 1`
calls: [pageAddress](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-page-evaluator-ts)
called by: [loadCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-loaders-card-loader-ts)

loadCards:26
**entry** · `in 0` · `out 3`
calls: [cardPages](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-loaders-card-loader-ts), [listCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-registries-card-registry-ts), [repeatedCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-registries-card-registry-ts)
called by: none

PLUGIN_FILES:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARD_PLUGINS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 85 steps

### Syntax kinds

identifier 30

property_identifier 24

member_expression 12

pair 12

string 9

string_fragment 9

import_statement 8

call_expression 8

### Once only

program 1

meta_property 1

predefined_type 1

arrow_function 1

required_parameter 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f116490c51d74d53b5d2ba932d2d7c2c7cb0405a650bba77c615ffdc76dbaada.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## persistence

A **concern** on the **infrastructure** layer holding **2** files, **267** lines of code, **49** definitions and **20** call edges.

### Stats

Files 2

Lines of code 267

Blank lines 28

Bytes 10970

Definitions 49

Exported 33

Callable 26

Call edges 20

isolated flow 30

leaf flow 9

relay flow 7

entry flow 3

Findings no anomalies

the folder's walk 1155 steps

### Files

[export.persistence.ts](#file-social-share-core-persistence-export-persistence-ts)

- Subject: export
- Concern: persistence
- Layer: infrastructure
- 78 lines of code
- 16 definitions
- 2 call edges

[image.persistence.ts](#file-social-share-core-persistence-image-persistence-ts)

- Subject: image
- Concern: persistence
- Layer: infrastructure
- 189 lines of code
- 33 definitions
- 18 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [persistence](#folder-social-share-core-persistence)

## export.persistence.ts

- Subject: export
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 78

Blank lines 8

Bytes 3003

Definitions 16

Exported 9

Callable 7

Call edges 2

isolated flow 11

leaf flow 3

entry flow 1

relay flow 1

Findings no anomalies

strayShares:60
**leaf** · `in 2` · `out 0`
calls: none
called by: [publishShares](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-export-persistence-ts), [mapFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts)

publishShares:68
**relay** · `in 1` · `out 1`
calls: [strayShares](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-export-persistence-ts)
called by: [exportCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts)

isAlive:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [holderOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-export-persistence-ts)

unpublishedShares:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [mapFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts)

holderOf:26
**entry** · `in 0` · `out 1`
calls: [isAlive](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-export-persistence-ts)
called by: none

TEXT:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_PROCESS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pid:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

holdCaptureLock:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

holder:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

servedName:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

named:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

published:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 310 steps

### Syntax kinds

identifier 145

arguments 45

call_expression 43

property_identifier 21

statement_block 19

member_expression 18

type_annotation 17

lexical_declaration 16

### Once only

program 1

try_statement 1

catch_clause 1

false 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.de9568865401f3f7b007a7f8352b0f688a50e27f2a1490ba4cb203c22fc1a980.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [persistence](#folder-social-share-core-persistence)

## image.persistence.ts

- Subject: image
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 189

Blank lines 20

Bytes 7967

Definitions 33

Exported 24

Callable 19

Call edges 18

isolated flow 19

leaf flow 6

relay flow 6

entry flow 2

Findings no anomalies

ledgerKeyOf:70
**leaf** · `in 5` · `out 0`
calls: none
called by: [keyOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts), [outdatedJobs](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [staleEntries](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [staleEntries](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [writeLedger](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)

readLedger:146
**leaf** · `in 3` · `out 0`
calls: none
called by: [exportCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts), [persist](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts), [outputFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts)

hashOf:49
**relay** · `in 2` · `out 4`
calls: [resolveCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [assetBytes](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [sheetBytes](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [samplesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts)
called by: [outdatedJobs](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [staleEntries](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)

writeLedger:179
**relay** · `in 2` · `out 1`
calls: [ledgerKeyOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)
called by: [exportCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts), [persist](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts)

staleEntries:134
**relay** · `in 1` · `out 4`
calls: [profilesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [hashOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [ledgerKeyOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [ledgerKeyOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)
called by: [outputFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts)

expectedImages:102
**relay** · `in 1` · `out 2`
calls: [imageFilesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [profilesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts)
called by: [missingImages](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)

writeImages:157
**relay** · `in 1` · `out 1`
calls: [outputsOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts)
called by: [persist](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts)

writeShareMap:204
**relay** · `in 1` · `out 1`
calls: [renderShareMap](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)
called by: [exportCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-coordinators-export-coordinator-ts)

sheetBytes:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [hashOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)

assetBytes:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [hashOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)

orphanImages:110
**leaf** · `in 1` · `out 0`
calls: none
called by: [outputFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts)

renderShareMap:194
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeShareMap](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)

outdatedJobs:118
**entry** · `in 0` · `out 4`
calls: [imageFilesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [profilesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-filename-converter-ts), [hashOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [ledgerKeyOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)
called by: none

missingImages:106
**entry** · `in 0` · `out 1`
calls: [expectedImages](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)
called by: none

SLASH:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hash:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

encoding:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

publicRoot:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shareFileIn:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shareEntriesOf:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profile:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

expected:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isLedgerRow:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pruneOrphans:171
**isolated** · `in 0` · `out 0`
calls: none
called by: none

orphans:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

live:185
**isolated** · `in 0` · `out 0`
calls: none
called by: none

merged:186
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:190
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pairs:195
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 845 steps

### Syntax kinds

identifier 373

arguments 109

call_expression 101

property_identifier 85

member_expression 73

required_parameter 58

type_annotation 52

import_specifier 43

### Once only

program 1

meta_property 1

ternary_expression 1

type_predicate_annotation 1

type_predicate 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c05af8363771e2c8c6c5a7db432234236f7ca4e92a001a17b3b99f77cebf7599.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## plugins

A **concern** on the **infrastructure** layer holding **1** file, **1** line of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 72

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the folder's walk 3 steps

### Files

[card.barrel.ts](#file-social-share-core-plugins-card-barrel-ts)

- outside the naming grammar
- 1 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [plugins](#folder-social-share-core-plugins)

## card.barrel.ts

- outside the naming grammar

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 72

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 3 steps

### Syntax kinds

property_identifier 2

program 1

expression_statement 1

call_expression 1

member_expression 1

meta_property 1

arguments 1

string 1

### Once only

program 1

expression_statement 1

call_expression 1

member_expression 1

meta_property 1

arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.635346cb202e73b52734c3455e7cfc3257b4c829fb336da053d61af582d1d118.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## probes

A **concern** on the **operations** layer holding **1** file, **34** lines of code, **9** definitions and **0** call edges.

### Stats

Files 1

Lines of code 34

Blank lines 3

Bytes 1655

Definitions 9

Exported 7

Callable 3

Call edges 0

isolated flow 9

Findings no anomalies

the folder's walk 171 steps

### Files

[image.probe.ts](#file-social-share-core-probes-image-probe-ts)

- Subject: image
- Concern: probe
- Layer: operations
- 34 lines of code
- 9 definitions
- 0 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [probes](#folder-social-share-core-probes)

## image.probe.ts

- Subject: image
- Concern: probe
- Layer: operations

### Stats

Files 1

Lines of code 34

Blank lines 3

Bytes 1655

Definitions 9

Exported 7

Callable 3

Call edges 0

isolated flow 9

Findings no anomalies

loopDurationOf:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ delay }:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inStep:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cycles:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

animationFindings:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checks:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cardMs:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loopMs:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 171 steps

### Syntax kinds

identifier 67

property_identifier 27

member_expression 23

call_expression 15

arguments 15

binary_expression 14

required_parameter 12

lexical_declaration 9

### Once only

program 1

if_statement 1

shorthand_property_identifier 1

type_predicate_annotation 1

type_predicate 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0189bee6c6b71f7a0b3d05c623bc75d35562cd581c9e3626cd288d2fe201cf4f.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## registries

A **concern** on the **infrastructure** layer holding **1** file, **19** lines of code, **6** definitions and **0** call edges.

### Stats

Files 1

Lines of code 19

Blank lines 5

Bytes 829

Definitions 6

Exported 4

Callable 4

Call edges 0

isolated flow 4

leaf flow 2

Findings no anomalies

the folder's walk 89 steps

### Files

[card.registry.ts](#file-social-share-core-registries-card-registry-ts)

- Subject: card
- Concern: registry
- Layer: infrastructure
- 19 lines of code
- 6 definitions
- 0 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [registries](#folder-social-share-core-registries)

## card.registry.ts

- Subject: card
- Concern: registry
- Layer: infrastructure

### Stats

Files 1

Lines of code 19

Blank lines 5

Bytes 829

Definitions 6

Exported 4

Callable 4

Call edges 0

isolated flow 4

leaf flow 2

Findings no anomalies

listCards:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [loadCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-loaders-card-loader-ts)

repeatedCards:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [loadCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-loaders-card-loader-ts)

cards:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

repeated:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registerCard:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

getCard:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 89 steps

### Syntax kinds

identifier 32

property_identifier 13

member_expression 12

arguments 9

call_expression 8

type_annotation 7

lexical_declaration 6

variable_declarator 6

### Once only

program 1

new_expression 1

if_statement 1

parenthesized_expression 1

binary_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.073ce37e9d6d077013cd33b72ccb55578dcde4f7f5db4c5a978dcdb73d9588d0.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## renderers

A **concern** on the **product** layer holding **4** files, **538** lines of code, **127** definitions and **35** call edges.

### Stats

Files 4

Lines of code 538

Blank lines 43

Bytes 22370

Definitions 127

Exported 33

Callable 34

Call edges 35

isolated flow 104

leaf flow 10

entry flow 8

relay flow 5

Findings no anomalies

the folder's walk 2229 steps

### Files

[grid.renderer.ts](#file-social-share-core-renderers-grid-renderer-ts)

- Subject: grid
- Concern: renderer
- Layer: product
- 183 lines of code
- 37 definitions
- 8 call edges

[image.renderer.ts](#file-social-share-core-renderers-image-renderer-ts)

- Subject: image
- Concern: renderer
- Layer: product
- 87 lines of code
- 26 definitions
- 7 call edges

[shader.renderer.ts](#file-social-share-core-renderers-shader-renderer-ts)

- Subject: shader
- Concern: renderer
- Layer: product
- 92 lines of code
- 28 definitions
- 1 call edges

[stage.renderer.ts](#file-social-share-core-renderers-stage-renderer-ts)

- Subject: stage
- Concern: renderer
- Layer: product
- 176 lines of code
- 36 definitions
- 19 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [renderers](#folder-social-share-core-renderers)

## grid.renderer.ts

- Subject: grid
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 183

Blank lines 12

Bytes 7194

Definitions 37

Exported 8

Callable 11

Call edges 8

isolated flow 31

entry flow 3

leaf flow 3

Findings no anomalies

pixels:48
**leaf** · `in 2` · `out 0`
calls: none
called by: [fit](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts), [fit](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts)

messageOf:52
**leaf** · `in 1` · `out 0`
calls: none
called by: [mountTile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts)

findingNote:56
**leaf** · `in 1` · `out 0`
calls: none
called by: [mountTile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts)

mountTile:80
**entry** · `in 0` · `out 4`
calls: [resolveCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [findingNote](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts), [messageOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts), [mountCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)
called by: none

playTile:61
**entry** · `in 0` · `out 2`
calls: [resolveCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [playWhileVisible](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts)
called by: none

fit:100
**entry** · `in 0` · `out 2`
calls: [pixels](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts), [pixels](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts)
called by: none

CLASS_SEPARATOR:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Tile:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Spread:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

report:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tileOf:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frame:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mounted:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stop:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

caption:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scale:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fitRow:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

gap:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

room:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

aspects:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

height:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spreadOf:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tiles:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

notes:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

meta:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

icon:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

element:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sizes:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

renderGrid:162
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

orphans:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byPage:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rank:173
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ordered:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spreads:177
**isolated** · `in 0` · `out 0`
calls: none
called by: none

header:178
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 751 steps

### Syntax kinds

identifier 319

property_identifier 119

member_expression 87

arguments 80

call_expression 76

type_annotation 42

required_parameter 42

string_fragment 36

### Once only

program 1

function_type 1

try_statement 1

catch_clause 1

if_statement 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a570a800b983604ab92a791a6bb4d147eebed62b636d6e0e8d430202d2e5cf1c.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [renderers](#folder-social-share-core-renderers)

## image.renderer.ts

- Subject: image
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 87

Blank lines 10

Bytes 3565

Definitions 26

Exported 5

Callable 7

Call edges 7

isolated flow 20

entry flow 3

relay flow 2

leaf flow 1

Findings no anomalies

failure:15
**leaf** · `in 5` · `out 0`
calls: none
called by: [createAnimationPass](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts), [createAnimationPass](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts), [decoderOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts), [frameAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts), [framesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts)

framesOf:42
**relay** · `in 1` · `out 2`
calls: [failure](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts), [frameAt](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts)
called by: [decodeOnce](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts)

frameAt:30
**relay** · `in 1` · `out 1`
calls: [failure](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts)
called by: [framesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts)

createAnimationPass:75
**entry** · `in 0` · `out 2`
calls: [failure](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts), [failure](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts)
called by: none

decoderOf:19
**entry** · `in 0` · `out 1`
calls: [failure](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts)
called by: none

decodeOnce:56
**entry** · `in 0` · `out 1`
calls: [framesOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-image-renderer-ts)
called by: none

DecodedFrame:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTEXT_KIND:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TYPE_HEADER:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MICROSECONDS_PER_MILLISECOND:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

response:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

type:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ image }:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ duration }:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bitmap:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

track:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indices:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decodedFrames:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decoder:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

framesFor:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decoding:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frames:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

delays:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frame:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 353 steps

### Syntax kinds

identifier 150

property_identifier 39

arguments 34

member_expression 32

call_expression 31

lexical_declaration 26

variable_declarator 26

type_annotation 23

### Once only

program 1

interface_declaration 1

interface_body 1

unary_expression 1

spread_element 1

try_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8a30fe97fb97ca73a20d92b21ca47ae9f9233f7e7e81eca982061d3b6faaa6a2.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [renderers](#folder-social-share-core-renderers)

## shader.renderer.ts

- Subject: shader
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 92

Blank lines 5

Bytes 3879

Definitions 28

Exported 13

Callable 4

Call edges 1

isolated flow 26

entry flow 1

leaf flow 1

Findings no anomalies

uniformData:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [createShaderPass](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-shader-renderer-ts)

createShaderPass:39
**entry** · `in 0` · `out 1`
calls: [uniformData](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-shader-renderer-ts)
called by: none

HEADER_FLOATS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLOAT_BYTES:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VERTICES:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VERTEX_ENTRY:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAGMENT_ENTRY:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTEXT_KIND:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ERROR_KIND:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VALIDATION_SCOPE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MESSAGE_SEPARATOR:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSITION_SEPARATOR:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

describe:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deviceOf:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

adapter:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

device:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

format:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

module:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

compiled:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

errors:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pipeline:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

failed:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buffer:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bindings:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

encoder:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pass:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 347 steps

### Syntax kinds

identifier 130

property_identifier 76

member_expression 50

arguments 41

call_expression 35

lexical_declaration 28

variable_declarator 28

pair 26

### Once only

program 1

template_string 1

unary_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.80dfe11532b0fd5b71ad96e4c1ff4b40ebb78860b62f6fc9cf7c227fb9208fba.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [renderers](#folder-social-share-core-renderers)

## stage.renderer.ts

- Subject: stage
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 176

Blank lines 16

Bytes 7732

Definitions 36

Exported 7

Callable 12

Call edges 19

isolated flow 27

leaf flow 5

relay flow 3

entry flow 1

Findings no anomalies

writeStyle:85
**leaf** · `in 8` · `out 0`
calls: none
called by: [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)

percent:21
**leaf** · `in 4` · `out 0`
calls: none
called by: [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)

pixels:25
**leaf** · `in 2` · `out 0`
calls: none
called by: [mountCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [mountCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)

place:95
**relay** · `in 1` · `out 13`
calls: [propertyOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-converters-style-converter-ts), [percent](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [percent](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [percent](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [percent](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [writeStyle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [writeStyle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [writeStyle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [writeStyle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [writeStyle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [writeStyle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [writeStyle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [writeStyle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)
called by: [paintLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)

mountCard:154
**relay** · `in 1` · `out 3`
calls: [paintLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [pixels](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [pixels](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)
called by: [mountTile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts)

paintLayer:118
**relay** · `in 1` · `out 2`
calls: [draw](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts), [place](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)
called by: [mountCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)

draw:131
**leaf** · `in 1` · `out 0`
calls: none
called by: [paintLayer](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)

factory:141
**leaf** · `in 1` · `out 0`
calls: none
called by: [canvasPasses](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)

canvasPasses:135
**entry** · `in 0` · `out 1`
calls: [factory](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-stage-renderer-ts)
called by: none

PERCENT:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLASS_SEPARATOR:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_FILTER:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANCHOR_SHIFT:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shiftOf:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

classOf:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shaderPassOf:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shader:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

animationPassOf:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

animation:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CANVAS_PASSES:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layerElement:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

className:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

width:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

height:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

attributes:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

written:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ placement }:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shift:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

canvas:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

elements:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

passes:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reported:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

element:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:182
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 778 steps

### Syntax kinds

identifier 325

property_identifier 120

member_expression 102

arguments 83

call_expression 73

type_identifier 54

type_annotation 52

string_fragment 48

### Once only

program 1

object_pattern 1

shorthand_property_identifier_pattern 1

array_pattern 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ae757d7b3cf10806c55c8b6b8a4c8072ba8ee37c0d262a566022642667baf9f4.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## reporters

A **concern** on the **operations** layer holding **1** file, **19** lines of code, **3** definitions and **1** call edge.

### Stats

Files 1

Lines of code 19

Blank lines 3

Bytes 746

Definitions 3

Exported 2

Callable 2

Call edges 1

entry flow 1

isolated flow 1

leaf flow 1

Findings no anomalies

the folder's walk 58 steps

### Files

[card.reporter.ts](#file-social-share-core-reporters-card-reporter-ts)

- Subject: card
- Concern: reporter
- Layer: operations
- 19 lines of code
- 3 definitions
- 1 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [reporters](#folder-social-share-core-reporters)

## card.reporter.ts

- Subject: card
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 19

Blank lines 3

Bytes 746

Definitions 3

Exported 2

Callable 2

Call edges 1

entry flow 1

isolated flow 1

leaf flow 1

Findings no anomalies

say:8
**leaf** · `in 4` · `out 0`
calls: none
called by: [conclude](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-reporters-card-reporter-ts), [heal](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts), [heal](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts), [heal](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts)

conclude:12
**entry** · `in 0` · `out 1`
calls: [say](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-reporters-card-reporter-ts)
called by: none

LINE_END:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 58 steps

### Syntax kinds

identifier 27

member_expression 8

property_identifier 8

binary_expression 6

string 5

type_annotation 5

import_statement 4

import_clause 4

### Once only

program 1

escape_sequence 1

readonly_type 1

array_type 1

type_identifier 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6dee1877d47630ca92752470872866a1b297b70e1fe87c360694a8b9fe18dfb8.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## schemas

A **concern** on the **infrastructure** layer holding **1** file, **27** lines of code, **5** definitions and **0** call edges.

### Stats

Files 1

Lines of code 27

Blank lines 4

Bytes 608

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

the folder's walk 18 steps

### Files

[card.schema.ts](#file-social-share-core-schemas-card-schema-ts)

- Subject: card
- Concern: schema
- Layer: infrastructure
- 27 lines of code
- 5 definitions
- 0 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [schemas](#folder-social-share-core-schemas)

## card.schema.ts

- Subject: card
- Concern: schema
- Layer: infrastructure

### Stats

Files 1

Lines of code 27

Blank lines 4

Bytes 608

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

STYLE_PROPERTIES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLACEMENT_MIN:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLACEMENT_MAX:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPACITY_MIN:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPACITY_MAX:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

string 21

string_fragment 21

identifier 6

export_statement 5

lexical_declaration 5

variable_declarator 5

number 4

program 1

### Once only

program 1

type_annotation 1

generic_type 1

type_identifier 1

type_arguments 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.977b350f4c3110cc3ebb46d25e3da10793be54bd44b90ba89c00da53b5d04eba.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## shaders

A **concern** on the **product** layer holding **1** file, **26** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 26

Blank lines 5

Bytes 718

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[stage.shader.wgsl](#file-social-share-core-shaders-stage-shader-wgsl)

- Subject: stage
- Concern: shader
- Layer: product
- 26 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [shaders](#folder-social-share-core-shaders)

## stage.shader.wgsl

- Subject: stage
- Concern: shader
- Layer: product

### Stats

Files 1

Lines of code 26

Blank lines 5

Bytes 718

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.68937c67173e9df05f3df01cc130cff8a9f905e7c1bade68a486585b86520212.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## styles

A **concern** on the **product** layer holding **2** files, **144** lines of code, **0** definitions and **0** call edges.

### Stats

Files 2

Lines of code 144

Blank lines 23

Bytes 3779

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[page.style.css](#file-social-share-core-styles-page-style-css)

- Subject: page
- Concern: style
- Layer: product
- 44 lines of code
- 0 definitions
- 0 call edges

[stage.style.css](#file-social-share-core-styles-stage-style-css)

- Subject: stage
- Concern: style
- Layer: product
- 100 lines of code
- 0 definitions
- 0 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [styles](#folder-social-share-core-styles)

## page.style.css

- Subject: page
- Concern: style
- Layer: product

### Stats

Files 1

Lines of code 44

Blank lines 8

Bytes 1381

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2712967e35ac9f1b8d11b25ee519f1545a74d232469f685b532e520deadadee9.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [styles](#folder-social-share-core-styles)

## stage.style.css

- Subject: stage
- Concern: style
- Layer: product

### Stats

Files 1

Lines of code 100

Blank lines 15

Bytes 2398

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.120aeec1cdb75545aba5bee5c562868bd3e98135c874322b5845c329f7e2ea60.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## timers

A **concern** on the **runtime** layer holding **1** file, **105** lines of code, **24** definitions and **3** call edges.

### Stats

Files 1

Lines of code 105

Blank lines 6

Bytes 3532

Definitions 24

Exported 23

Callable 10

Call edges 3

isolated flow 17

leaf flow 4

relay flow 2

entry flow 1

Findings no anomalies

the folder's walk 371 steps

### Files

[stage.timer.ts](#file-social-share-core-timers-stage-timer-ts)

- Subject: stage
- Concern: timer
- Layer: runtime
- 105 lines of code
- 24 definitions
- 3 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [timers](#folder-social-share-core-timers)

## stage.timer.ts

- Subject: stage
- Concern: timer
- Layer: runtime

### Stats

Files 1

Lines of code 105

Blank lines 6

Bytes 3532

Definitions 24

Exported 23

Callable 10

Call edges 3

isolated flow 17

leaf flow 4

relay flow 2

entry flow 1

Findings no anomalies

pause:50
**leaf** · `in 2` · `out 0`
calls: none
called by: [fail](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts), [playWhileVisible](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts)

settle:59
**leaf** · `in 2` · `out 0`
calls: none
called by: [runFfmpeg](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts), [nextPaint](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-stage-entrypoint-ts)

playWhileVisible:42
**relay** · `in 1` · `out 1`
calls: [pause](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts)
called by: [playTile](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-renderers-grid-renderer-ts)

fail:54
**relay** · `in 1` · `out 1`
calls: [pause](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts)
called by: [runFfmpeg](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-adapters-image-adapter-ts)

samplesOf:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [hashOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts)

startClock:90
**leaf** · `in 1` · `out 0`
calls: none
called by: [play](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts)

play:62
**entry** · `in 0` · `out 1`
calls: [startClock](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts)
called by: none

span:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sampleAt:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raw:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sequenceIndexAt:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

remaining:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Playback:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

observer:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

samples:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

started:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shown:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

handle:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tick:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 371 steps

### Syntax kinds

identifier 163

property_identifier 41

type_annotation 35

member_expression 34

arguments 29

required_parameter 27

predefined_type 27

call_expression 27

### Once only

program 1

array 1

throw_statement 1

array_pattern 1

augmented_assignment_expression 1

interface_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.df402dbd5e4619bc385abee2a2ebf15af6dc0b385b7a0bcb19ff25ebcdb7d233.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core)

## validators

A **concern** on the **processing** layer holding **3** files, **360** lines of code, **86** definitions and **37** call edges.

### Stats

Files 3

Lines of code 360

Blank lines 37

Bytes 16094

Definitions 86

Exported 23

Callable 33

Call edges 37

isolated flow 55

leaf flow 11

entry flow 10

relay flow 10

Findings no anomalies

the folder's walk 1792 steps

### Files

[card.validator.ts](#file-social-share-core-validators-card-validator-ts)

- Subject: card
- Concern: validator
- Layer: processing
- 146 lines of code
- 28 definitions
- 17 call edges

[loop.validator.ts](#file-social-share-core-validators-loop-validator-ts)

- Subject: loop
- Concern: validator
- Layer: processing
- 126 lines of code
- 40 definitions
- 16 call edges

[page.validator.ts](#file-social-share-core-validators-page-validator-ts)

- Subject: page
- Concern: validator
- Layer: processing
- 88 lines of code
- 18 definitions
- 4 call edges

[root](#folder-social-share) [core](#folder-social-share-core) [validators](#folder-social-share-core-validators)

## card.validator.ts

- Subject: card
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 146

Blank lines 13

Bytes 6482

Definitions 28

Exported 7

Callable 12

Call edges 17

isolated flow 17

entry flow 4

leaf flow 4

relay flow 3

Findings no anomalies

within:52
**leaf** · `in 6` · `out 0`
calls: none
called by: [layerFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [layerFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [layerFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [timelineFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [timelineFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [timelineFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)

finding:42
**leaf** · `in 2` · `out 0`
calls: none
called by: [validateCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [validateCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)

resolvedFindings:73
**relay** · `in 1` · `out 1`
calls: [resolveCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: [frameFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)

frameFindings:81
**relay** · `in 1` · `out 1`
calls: [resolvedFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)
called by: [specFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)

seamOf:119
**relay** · `in 1` · `out 1`
calls: [loopFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)
called by: [specFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)

targetFindings:93
**leaf** · `in 1` · `out 0`
calls: none
called by: [specFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)

layerSetFindings:111
**leaf** · `in 1` · `out 0`
calls: none
called by: [specFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)

specFindings:127
**entry** · `in 0` · `out 4`
calls: [frameFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [layerSetFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [seamOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [targetFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)
called by: none

validateCards:138
**entry** · `in 0` · `out 4`
calls: [finding](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [finding](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [brandFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-page-validator-ts), [coverageFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-page-validator-ts)
called by: none

layerFindings:56
**entry** · `in 0` · `out 3`
calls: [within](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [within](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [within](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)
called by: none

timelineFindings:102
**entry** · `in 0` · `out 3`
calls: [within](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [within](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts), [within](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)
called by: none

SLASH:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKSLASH:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLUGIN_MARK:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folderOf:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ placement }:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numbers:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

messages:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frame:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ fps, frames, keyFrame }:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layerIds:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

timeline:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

origins:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sound:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 688 steps

### Syntax kinds

identifier 311

member_expression 84

property_identifier 84

arguments 63

call_expression 59

array 43

import_specifier 42

required_parameter 39

### Once only

program 1

escape_sequence 1

object 1

type_arguments 1

for_statement 1

augmented_assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6a6835843272a9c1dc99e1f64b2ff818805174e7808a7c1f06d0f086581a3dfa.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [validators](#folder-social-share-core-validators)

## loop.validator.ts

- Subject: loop
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 126

Blank lines 16

Bytes 5772

Definitions 40

Exported 12

Callable 15

Call edges 16

isolated flow 26

leaf flow 5

relay flow 5

entry flow 4

Findings no anomalies

isDigit:11
**leaf** · `in 5` · `out 0`
calls: none
called by: [continuesNumber](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [continuesNumber](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [startsFraction](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [startsNumber](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [startsNumber](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)

signatureOf:77
**leaf** · `in 3` · `out 0`
calls: none
called by: [numbersOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [seamBreaks](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [seamBreaks](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)

startsFraction:15
**relay** · `in 2` · `out 1`
calls: [isDigit](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)
called by: [startsNumber](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [startsNumber](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)

startsNumber:19
**relay** · `in 1` · `out 4`
calls: [isDigit](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [isDigit](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [startsFraction](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [startsFraction](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)
called by: [textTokens](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)

continuesNumber:26
**relay** · `in 1` · `out 2`
calls: [isDigit](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [isDigit](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)
called by: [numberEnd](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)

textTokens:45
**relay** · `in 1` · `out 1`
calls: [startsNumber](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)
called by: [numbersOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)

sameText:71
**relay** · `in 1` · `out 1`
calls: [sameToken](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)
called by: [seamBreaks](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)

sameToken:64
**leaf** · `in 1` · `out 0`
calls: none
called by: [sameText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)

turnsAtSeam:103
**leaf** · `in 1` · `out 0`
calls: none
called by: [velocityBreaks](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)

loopFindings:129
**leaf** · `in 1` · `out 0`
calls: none
called by: [seamOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)

seamBreaks:82
**entry** · `in 0` · `out 3`
calls: [sameText](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [signatureOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [signatureOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)
called by: none

numbersOf:93
**entry** · `in 0` · `out 2`
calls: [signatureOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts), [textTokens](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)
called by: none

numberEnd:37
**entry** · `in 0` · `out 1`
calls: [continuesNumber](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)
called by: none

velocityBreaks:111
**entry** · `in 0` · `out 1`
calls: [turnsAtSeam](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-loop-validator-ts)
called by: none

DIGITS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIGNS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POINT:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPONENTS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

letter:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

word:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

a:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

b:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

placement }:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

other:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stepsOf:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

steps:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

largest:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaving:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entering:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frames:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first = []]:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

series:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

width:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

breaks:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readsTime:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 691 steps

### Syntax kinds

identifier 315

property_identifier 75

arguments 73

member_expression 73

call_expression 69

binary_expression 50

required_parameter 49

type_annotation 46

### Once only

program 1

else_clause 1

object_pattern 1

shorthand_property_identifier_pattern 1

rest_pattern 1

type_predicate_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6c4c7ca87ada5d15c56223f087e524a17e89de28d7c3bd692ffd6d60a0460066.generated.txt)

[root](#folder-social-share) [core](#folder-social-share-core) [validators](#folder-social-share-core-validators)

## page.validator.ts

- Subject: page
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 88

Blank lines 8

Bytes 3840

Definitions 18

Exported 4

Callable 6

Call edges 4

isolated flow 12

entry flow 2

leaf flow 2

relay flow 2

Findings no anomalies

coverageFindings:80
**relay** · `in 1` · `out 1`
calls: [coverageOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-page-validator-ts)
called by: [validateCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)

brandFindings:87
**relay** · `in 1` · `out 1`
calls: [brandOf](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-page-validator-ts)
called by: [validateCards](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-card-validator-ts)

coverageOf:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [coverageFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-page-validator-ts)

brandOf:64
**leaf** · `in 1` · `out 0`
calls: none
called by: [brandFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-validators-page-validator-ts)

shownContent:31
**entry** · `in 0` · `out 1`
calls: [resolveCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: none

overflowsOf:43
**entry** · `in 0` · `out 1`
calls: [resolveCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts)
called by: none

FONT_SIZE:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

serving:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHOWN_KINDS:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

size:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

room:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shown:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missing:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

overflows:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pages:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 413 steps

### Syntax kinds

identifier 162

property_identifier 85

member_expression 75

arguments 30

call_expression 27

required_parameter 25

type_identifier 22

binary_expression 22

### Once only

program 1

expression_statement 1

subscript_expression 1

unary_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.720430be82090578dafb00c507dbe457a3a60a9c47dd498ebd30effbc50ca26c.generated.txt)

[root](#folder-social-share)

## runtime

A **container** holding **3** files, **268** lines of code, **44** definitions and **14** call edges.

### Stats

Files 3

Lines of code 268

Blank lines 21

Bytes 10733

Definitions 44

Exported 0

Callable 10

Call edges 14

isolated flow 36

entry flow 4

relay flow 3

leaf flow 1

Findings no anomalies

the folder's walk 919 steps

### Folders

[entrypoints](#folder-social-share-runtime-entrypoints)

A **concern** on the **runtime** layer holding **3** files, **268** lines of code, **44** definitions and **14** call edges.

[root](#folder-social-share) [runtime](#folder-social-share-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **3** files, **268** lines of code, **44** definitions and **14** call edges.

### Stats

Files 3

Lines of code 268

Blank lines 21

Bytes 10733

Definitions 44

Exported 0

Callable 10

Call edges 14

isolated flow 36

entry flow 4

relay flow 3

leaf flow 1

Findings no anomalies

### Files

[card.entrypoint.ts](#file-social-share-runtime-entrypoints-card-entrypoint-ts)

- Subject: card
- Concern: entrypoint
- Layer: runtime
- 66 lines of code
- 6 definitions
- 0 call edges

[stage.entrypoint.ts](#file-social-share-runtime-entrypoints-stage-entrypoint-ts)

- Subject: stage
- Concern: entrypoint
- Layer: runtime
- 90 lines of code
- 16 definitions
- 4 call edges

[validation.entrypoint.ts](#file-social-share-runtime-entrypoints-validation-entrypoint-ts)

- Subject: validation
- Concern: entrypoint
- Layer: runtime
- 112 lines of code
- 22 definitions
- 10 call edges

[root](#folder-social-share) [runtime](#folder-social-share-runtime) [entrypoints](#folder-social-share-runtime-entrypoints)

## card.entrypoint.ts

- Subject: card
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 66

Blank lines 2

Bytes 2275

Definitions 6

Exported 0

Callable 0

Call edges 0

isolated flow 6

Findings no anomalies

argv:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stage:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

specs:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 181 steps

### Syntax kinds

identifier 87

property_identifier 34

import_specifier 24

pair 20

call_expression 17

arguments 17

member_expression 14

string 11

### Once only

program 1

try_statement 1

arrow_function 1

formal_parameters 1

required_parameter 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4cd7dd7cba1d67988f9d7a7530b3bbb9adaa0e9442553b83b7748452ac542a7a.generated.txt)

[root](#folder-social-share) [runtime](#folder-social-share-runtime) [entrypoints](#folder-social-share-runtime-entrypoints)

## stage.entrypoint.ts

- Subject: stage
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 90

Blank lines 5

Bytes 3720

Definitions 16

Exported 0

Callable 5

Call edges 4

isolated flow 13

relay flow 2

entry flow 1

Findings no anomalies

render:45
**relay** · `in 1` · `out 2`
calls: [resolveCard](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-evaluators-card-evaluator-ts), [nextPaint](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-stage-entrypoint-ts)
called by: [showCapture](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-stage-entrypoint-ts)

nextPaint:31
**relay** · `in 1` · `out 1`
calls: [settle](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-timers-stage-timer-ts)
called by: [render](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-stage-entrypoint-ts)

showCapture:41
**entry** · `in 0` · `out 1`
calls: [render](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-stage-entrypoint-ts)
called by: none

messageOf:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mounted:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

captureTarget:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

card:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profileId:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

captured:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profile:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

host:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

query:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stopGrid:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 324 steps

### Syntax kinds

identifier 151

property_identifier 46

member_expression 39

arguments 36

call_expression 31

import_specifier 21

string 18

import_statement 16

### Once only

program 1

ternary_expression 1

object_type 1

shorthand_property_identifier 1

null 1

try_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cd76e27c87b5e0f1417d2fd589a412f6d7b91817a9e982eb4b5827ddee66e020.generated.txt)

[root](#folder-social-share) [runtime](#folder-social-share-runtime) [entrypoints](#folder-social-share-runtime-entrypoints)

## validation.entrypoint.ts

- Subject: validation
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 112

Blank lines 14

Bytes 4738

Definitions 22

Exported 0

Callable 5

Call edges 10

isolated flow 17

entry flow 3

leaf flow 1

relay flow 1

Findings no anomalies

mapFindings:80
**relay** · `in 1` · `out 2`
calls: [strayShares](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-export-persistence-ts), [unpublishedShares](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-export-persistence-ts)
called by: [outputFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts)

isShareMapModule:67
**leaf** · `in 1` · `out 0`
calls: none
called by: [shareMap](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts)

outputFindings:93
**entry** · `in 0` · `out 4`
calls: [orphanImages](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [readLedger](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [staleEntries](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-persistence-image-persistence-ts), [mapFindings](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts)
called by: none

heal:106
**entry** · `in 0` · `out 3`
calls: [say](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-reporters-card-reporter-ts), [say](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-reporters-card-reporter-ts), [say](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-core-reporters-card-reporter-ts)
called by: none

shareMap:71
**entry** · `in 0` · `out 1`
calls: [isShareMapModule](34-Anatomy.Bane's-Lab-Social-Share#file-social-share-runtime-entrypoints-validation-entrypoint-ts)
called by: none

ShareMapModule:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RENDERS:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHARES:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRESH_QUERY:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHARE_EXPORT:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loader:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

specs:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

specFindings:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

location:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

module:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

expected:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mapCurrent:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missing:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

capture:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 414 steps

### Syntax kinds

identifier 180

property_identifier 63

arguments 48

call_expression 47

member_expression 35

import_specifier 33

pair 27

string 25

### Once only

program 1

interface_declaration 1

interface_body 1

property_signature 1

type_predicate_annotation 1

type_predicate 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ffd43e9696ef286cea20406c0fcfa904761b016345b4270a53257ac338f912df.generated.txt)

[root](#folder-social-share)

## types

A **container** holding **3** files, **268** lines of code, **54** definitions and **0** call edges.

### Stats

Files 3

Lines of code 268

Blank lines 52

Bytes 8197

Definitions 54

Exported 53

Callable 0

Call edges 0

isolated flow 54

Findings no anomalies

the folder's walk 427 steps

### Files

[card.types.ts](#file-social-share-types-card-types-ts)

- Subject: card
- Concern: types
- Layer: infrastructure
- 193 lines of code
- 39 definitions
- 0 call edges

[image.types.ts](#file-social-share-types-image-types-ts)

- Subject: image
- Concern: types
- Layer: infrastructure
- 20 lines of code
- 4 definitions
- 0 call edges

[stage.types.ts](#file-social-share-types-stage-types-ts)

- Subject: stage
- Concern: types
- Layer: infrastructure
- 55 lines of code
- 11 definitions
- 0 call edges

[root](#folder-social-share) [types](#folder-social-share-types)

## card.types.ts

- Subject: card
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 193

Blank lines 38

Bytes 5810

Definitions 39

Exported 38

Callable 0

Call edges 0

isolated flow 39

Findings no anomalies

Profile:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Timeline:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FrameContext:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Expr:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Anchor:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Placement:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Orientation:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TextAlign:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayoutSlot:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OrientedLayout:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SlotOptions:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EffectKind:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Effect:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StyleMap:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerBase:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TextLayer:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BoxLayer:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ImageLayer:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ShaderLayer:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnimationLayer:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Layer:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerKind:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CardInput:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CardSpec:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CardPage:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageCardOptions:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ResolvedPlacement:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ResolvedLayer:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ResolvedCard:171
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CardFinding:182
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Curve:187
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RegisteredCard:189
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CardContext:195
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageSlot:202
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ColumnRow:204
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ColumnRowSpec:206
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ColumnSpec:213
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ColumnEntry:221
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ColumnBox:226
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 292 steps

### Syntax kinds

type_annotation 130

property_signature 127

property_identifier 127

type_identifier 113

predefined_type 102

export_statement 38

literal_type 33

string 33

### Once only

program 1

parenthesized_type 1

constraint 1

lookup_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5aa32fed52183b76afa2fdce4466765dc355b3a01e9d2771cecae2ae427fb6a9.generated.txt)

[root](#folder-social-share) [types](#folder-social-share-types)

## image.types.ts

- Subject: image
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 20

Blank lines 3

Bytes 545

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

RenderedImage:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ImageSize:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ShareEntry:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ShareLedger:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 26 steps

### Syntax kinds

property_signature 13

property_identifier 13

type_annotation 13

predefined_type 11

type_identifier 9

export_statement 4

interface_declaration 3

interface_body 3

### Once only

program 1

type_alias_declaration 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.10703ab1927b07b45dbc6277f4062103cab1ad571aebf908443e89c04b725671.generated.txt)

[root](#folder-social-share) [types](#folder-social-share-types)

## stage.types.ts

- Subject: stage
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 55

Blank lines 11

Bytes 1842

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

LoadedCards:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ShaderFrame:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ShaderPass:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnimationPass:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerPass:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MountedCard:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CaptureJob:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ExportOptions:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ExportResult:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CaptureOptions:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StageServer:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 109 steps

### Syntax kinds

type_annotation 39

property_signature 32

property_identifier 32

type_identifier 29

predefined_type 29

identifier 14

export_statement 11

readonly_type 11

### Once only

program 1

type_alias_declaration 1

union_type 1

literal_type 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ff6953d5003c514d08abe822e8a9c0eb338b8b6d6926a21603ea27f0aa31130b.generated.txt)

---

[Bane's Lab Server](33-Anatomy.Bane's-Lab-Server) · [Codebase Testing](35-Anatomy.Codebase-Testing)
