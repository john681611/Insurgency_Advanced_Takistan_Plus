Insurgency Advanced Takistan Plus

The Insurgency Advanced scenario on the Takistan Plus map.

Mission: {1C8ABB271509560D}Missions/INA_TakistanPlus.conf (use this as scenarioId in serverconfig.json)
World:   worlds/INA_TakistanPlus.ent, a sub-scene of Takistan Plus's worlds/TakistanPlus.ent

Layers (worlds/INA_TakistanPlus_Layers):
- Systems: the Insurgency Advanced game mode, with the FIA faction made playable
- Caches: cache spawn points, spread around every named town, base and site (126 points)
- Props, SafeZone, INS_Spawns: the player base at the airfield
- Patrol_Zones: empty

The AI world and navmeshes come from the parent world. Takistan Plus places SCR_AIWorld_Takistan, and the
Takistan Plus Navmesh & GM mod provides its navmeshes.

Units are not set here. Load Insurgency Advanced Middle East for Middle East Insurgents units; without it
the scenario uses Insurgency Advanced's default enemy.

Requires:
- Takistan Plus Navmesh & GM (696D0A6913DA76A7), which brings in Takistan Plus and Takistan
- Insurgency Advanced (78926100260C48E5)

Known limits: there is no baked defence slot cache for Takistan, so on a dedicated server defences rely on
the live slot scan.
