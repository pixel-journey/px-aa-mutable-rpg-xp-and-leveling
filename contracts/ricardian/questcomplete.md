---
spec_version: "0.2.0"
title: Complete a quest and update RPG progress
summary: The asset owner records quest progress (XP, level and durability) in the asset's mutable data.
icon:
---

## Intent

The owner of the asset (`asset_owner`) asks this contract to record that a quest was completed for the asset `asset_id`, adding `xp_gained` experience points.

`xp_gained` must be a whole number from 1 to 10000. The action must be authorized by `asset_owner`.

## Intended effect

When fully implemented, the contract reads the asset's current mutable data from the AtomicAssets `atomicassets` contract, checks that the stored level already matches the stored XP, checks that the item is not broken, then writes back the **complete** mutable data map with:

- `xp` increased by `xp_gained`,
- `level` recalculated as 1 + XP / 100 (whole-number division),
- `durability` reduced by 1,

keeping every other stored key unchanged. Writing only the changed keys would erase the rest of the map, so the full map must always be written.

## Current status

This contract is an educational sketch and has not been deployed. The GitHub Actions CI in this repository compiles `contracts/src/px_mutable_engine.cpp`, but the code still uses fixed local values (0 XP, level 1, durability 100) and discards the computed result. It does not read or write AtomicAssets data, so calling it today does not change any asset. See `PRODUCTION-CHECKLIST.md` for the steps that remain before it could be used.
