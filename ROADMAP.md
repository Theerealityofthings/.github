# Roadmap

What I still want to do, roughly in order. Boxes are ticked only when something is really finished. There are no dates, because most steps depend on how the one before turns out.

```mermaid
flowchart LR
  A["1. Finish the<br/>first layout"] --> B["2. Type on it<br/>and publish"]
  B --> C["3. Troter for<br/>any keyboard"]
  C --> D["4. Redraw and<br/>order Tetra"]
  D --> E["5. Test the boards,<br/>write the firmware"]
  E --> F["6. Computer and<br/>battery inside"]
  S1["Simul desk tests"] --> S2["One display"] --> S3["Two displays"] --> S4["First wearable pair"]
  F --> G["Tetra and Simul<br/>on one cable"]
  S4 --> G
```

## 1. Troter: finish the first layout

[Troter](https://github.com/Theerealityofthings/Troter) is my program that generates letter layouts.

- [ ] Finish the search for its first layout, for Tetra and in English
- [ ] Get same finger twice much lower. It was still too high in the first version I put online
- [ ] Check it on texts the search never used
- [ ] Type on it for a few weeks before calling it final

## 2. Troter: share it

- [x] Put the program on GitHub
- [x] Put a first full write-up on GitHub
- [ ] Finish the write-up and share it with the AKL (alternative keyboard layouts) community

## 3. Troter: layouts for any keyboard, in any language

- [ ] Column-stagger keyboards, ordinary keyboards and other sizes
- [ ] Other languages
- [x] A first page that generates layouts in the browser
- [ ] An app that anyone can run, with settings for your own hands

## 4. Tetra: boards ready to order

- [ ] Redraw the boards for 19 keys per half with the straight thumb row
- [ ] Print the plan at full size and check it against a real hand
- [ ] Test 15 mm between rows. One study found 15.5 mm worse than 16 mm on ordinary keyboards ([Pereira 2014](https://doi.org/10.1177/0018720813502524), abstract only)
- [ ] Work out how much computing and battery fits in both halves without bulk
- [ ] Measure sample switches before ordering plates
- [ ] Redraw the case and keycaps, and get someone qualified to check them
- [ ] Order a first small batch

## 5. Tetra: make it work

- [ ] Power up one half, then both, and measure noise on every key
- [ ] Measure the delay from key to cable with a scope, press and release
- [ ] Write my own firmware, including what the layout needs
- [ ] Build Tial, the settings app
- [ ] Make a plugin so games that read analog keys can use Tetra
- [ ] Shipped setups for gaming and typing, switched with one key

## 6. Tetra: more than a keyboard

- [ ] A computer module and battery inside the case
- [ ] One cable to Simul for typing, app windows and power
- [ ] Thigh-strap mount, tested while walking and sitting

## 7. Simul: one test at a time

- [ ] Round 1 (under $400): webcam hand test, cheap eye camera, a test board with the same chip
- [ ] Hear back from a display maker about a two-eye test unit (asked on 22 December 2026)
- [ ] Round 2: one display. Is text sharp and comfortable indoors and in shade?
- [ ] Measure flicker, and dim by current instead of blinking
- [ ] Two displays on a stiff bar, without double vision
- [ ] Hinge and battery tips: 10,000 folds, 1,000 swaps
- [x] Decide where microphones and speakers go: bone speakers in the battery tips, a voice sensor in a nose pad, two microphones in the bridge
- [ ] Test the bone speakers behind the ear and in front of it
- [ ] Find a 5G modem that supports normal and emergency calls
- [ ] Get an antenna specialist to design the 5G antenna and its shield, and measure how much reaches the head
- [ ] Red-only light at night
- [ ] Print a mock-up of the frame and wear it
- [ ] First wearable pair
- [ ] Safety reviews: infrared light, radio exposure, batteries, heat

## 8. Maybe a company

- [ ] Find out whether anyone else wants this
- [ ] Work out what each product really costs to make, and only then set prices
- [ ] Certification (FCC and CE), USB vendor ID, patent check
- [ ] A website, once there is something true to show on it

## Saved for later

- **Una**, a small robot that follows you, carries the internet for Simul and is the camera for video calls ([the idea](https://github.com/Theerealityofthings/simul/blob/main/spec.md#una-the-robot))
- **Tetra Col**, a column-stagger version of Tetra
- **Geminal**, a second keyboard with six- or eight-sided keys ([first study](https://github.com/Theerealityofthings/Tetra/tree/main/geminal))
- A magnetic thumbstick half for gaming
- A large, very fast touchpad for the other hand (280 × 140 mm)
- A sensor directly under each switch with its own fast converter
- A newer controller that can scan the keys by itself
