# This is an feature in the upcoming 1.3.148 version 

---

### Each water type has 4 traits : 1) `heatIndex`, 2) `isRadioactive`, 3) `isDirty`, 4) `isSalty`

---

## 1) `heatIndex` - temperature index.

For normal temperature water (`RADIOACTIVE`, `DIRTY`, `SALTY`, `CLEAN`) it is 0

For all 4 `COLD` (`RADIOACTIVE_COLD`, `DIRTY_COLD`, `SALTY_COLD`, `CLEAN_COLD`) it is -1

For `RADIOACTIVE_FROSTY` and `FROSTY` it is -2

For all 4 `WARM` (`RADIOACTIVE_WARM`, `DIRTY_WARM`, `SALTY_WARM`, `CLEAN_WARM`) it is 1

For `RADIOACTIVE_HOT` and `HOT` it is 2

`heatIndex` is used in generating recipes related to temperature changes

When you heat water, this index increases by 1, and when you cool it, it decreases by 1

As an example, let's take the water type `CLEAN`, it has a `heatIndex` of 0 , if we put the water type `CLEAN` in the furnace, the resulting water will be water with `heatIndex` 0+1=1

Since `CLEAN` doesn't have additional traits, we will skip them

Then the system finds water in accordance with the new parameters, that is, with `heatIndex` 1 and without additional parameters

This type of water is `CLEAN_WARM`.

Therefore, when heating, `CLEAN` -> `CLEAN_WARM`

---

## 2) `isRadioactive` - indicates that the water is radioactive

The strongest trait, applies to absolutely all types of water, cannot be removed*

If you drink water with this trait, you will get a little radiation (if Hbm's NTM is installed)

Only found in NTM crater biomes

"*" - Can be cleaned in Radiolysis Chamber (Radioisotope Thermoelectric Generator and Radiolysis Chamber), [100mb radioactive water -> 100mb water]

---

## 3) `isDirty` - indicates that the water is dirty

Applies to all types of water except `FROSTY` and `HOT`, can be removed

For removal by heat, the original water must have `heatIndex` >= 0, otherwise it will remain dirty (e.g. `DIRTY_COLD`, when heated gives `DIRTY`)

For removal by cold, the original water must have `heatIndex` < 0, otherwise it will remain dirty

---


## 4) `isSalty` - indicates that the water is salty

Exactly the same as `isDirty`:

Applies to all types of water except `FROSTY` and `HOT`, can be removed

To remove with heat, the original water must have `heatIndex` >= 0, otherwise it will remain salty (e.g. `SALTY_COLD`, when heated gives `SALTY`)

To remove with cold, the original water must have `heatIndex` < 0, otherwise it will remain salty

---

# Changing traits

### Crafting Table / Furnace


![2025-03-09_12 50 24](https://github.com/user-attachments/assets/b6ae6497-949d-45c9-8eb3-d728ebabdf5d)
![2025-03-09_12 50 29](https://github.com/user-attachments/assets/c0bad2bf-9af4-4688-acda-62509e95ebbc)
![2025-03-09_12 50 32](https://github.com/user-attachments/assets/610cf080-901a-438b-8ab7-90bf821c0551)
![2025-03-09_12 50 57](https://github.com/user-attachments/assets/a1f74f18-fff0-48ca-b356-06174c2a2167)

---

### Cauldron

*A more profitable option because it allows you to change 3 bottles at a time*


https://github.com/user-attachments/assets/aa648bbd-4c87-47fb-b439-d362f041da39

