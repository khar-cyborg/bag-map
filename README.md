# 🎒 Ghost X Bag Map

An interactive 3D packing guide for the **GODS Ghost X**, the hard-shell anti-theft office backpack. Turn the bag, open the back panel and see exactly where each thing goes.

**▶ Live page:** https://khar-cyborg.github.io/bag-map/

![Ghost X Bag Map preview](og.png)

## ✨ What it does

| Feature | What you get |
|---|---|
| 🔄 **Turn and open** | Drag to turn the bag, switch between Front, Back and Opened, and watch the back panel fold down. |
| 🗺️ **Pocket map** | Every zone and pocket has a code (S, L, O, M). Pick one on the bag or in the list to see what goes there and why. |
| 📦 **Pack it** | Six steps, heavy things first and the laptop last, each shown on the 3D bag. |
| 🌀 **Spin** | The bag turns on its own while it opens, closes and slides the laptop in and out. |
| ✅ **Before you leave** | A daily checklist, saved only in your browser and cleared the next day. |
| 🌗 **Light and dark** | Follows your device's theme and works on phones. |

## 🧭 The bag at a glance

| Code | Zone | Best for |
|---|---|---|
| **S** | Outside zip pockets | ID card and small things you need without opening the bag |
| **L** | Padded laptop sleeve | Laptops up to 15.6 in, against your back |
| **O** | Organiser panel | Wallet, keys, power bank, mouse, earbuds |
| **M** | Main hard-shell compartment | Lunch box, charger, notebook |

The kit shown is an example. Pocket layout is drawn from photos of an owner's bag; size and weight are estimates.

## 🛠️ How it's built

- One self-contained `index.html`: no build step and no tracking.
- 3D with [three.js](https://threejs.org/) 0.170, served from this repo (`vendor/three`), so the page doesn't depend on an outside CDN.
- If 3D can't run, the pocket list, packing order and checklist still work.

To run it locally, open a terminal in the folder and start any static server, for example `python -m http.server`, then open http://localhost:8000.

## ℹ️ About

A fan project by a Ghost X owner. Not affiliated with or endorsed by GODS. GODS and Ghost X are names of their owner and are used only to describe the bag.

Page code: [MIT License](LICENSE). three.js: MIT, see `vendor/three/LICENSE`.
