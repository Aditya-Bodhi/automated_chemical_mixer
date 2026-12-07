# Automated Chemical Mixer

This repository contains the final-year Diploma major project, the **Automated Chemical Mixer**: a microcontroller-based system that dispenses two liquids in user-defined volumes and mixes them for a set duration.

---

## Construction

The mixer is built on a **two-level frame**.

**Top Level**
- Two liquid containers, one for each chemical.
- A control panel with:
  - a 16×2 LCD display
  - a 4×4 tactile keypad

**Bottom Level**
- Two diaphragm pumps, each connected to one of the top containers through flexible silicone tubing.
- A mixer motor mounted with its shaft facing downward, fitted with a socket key (coupler).
- The mixing container, which consists of:
  - an acrylic strip that holds the stirring rod
  - a stirring rod made from a bolt, mounted on a ball bearing so it spins freely
  - a bolt head that engages with the motor's socket key

---

## Working

1. **Input:** Using the keypad and LCD, the user selects which liquid to dispense, how much volume of each, and the total mixing time.
2. **Dispensing:** The diaphragm pumps draw liquid from the top containers through the silicone tubes and deliver the chosen volume into the mixing container.
3. **Coupling:** The motor's socket key engages with the head of the bolt (the stirring rod).
4. **Mixing:** The motor spins the bolt, which stirs the liquids for the programmed duration.
5. **Completion:** When the timer ends, the motor stops and the process is complete.
