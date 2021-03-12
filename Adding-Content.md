# Pilot Liveries

```text
OpenBFS DATAS\TEST
LoadMaterialLib	CHARACTERS\LIVERY_LIBS\TEST
CloseBFS

AddPilotLivery <HEAD|BODY|CHEST|LEGS><Type ID> <Livery ID> <Translation Text ID> "<ALWAYS|NONE|<Race Name String>>" <NONE|<Bonus Code>>
AddPilotLiveryColor <HEAD|BODY|CHEST|LEGS><Type ID> <Livery ID> R128G0B0 R0G128B0 R0G0B128 R128G128B128
EndOfParsePilotLivery 13018790
```

The Livery Itself:

* Bitmap_Z referenced by the Material_Z -> diffuse and specular map
* Material_Z referenced by the MaterialAnim_Z
* MaterialAnim_Z referenced by the MaterialObj_Z -> Accessed from the MaterialObj_Z by index in the <HEAD|BODY|CHEST|LEGS> array
* MaterialObj_Z loaded by a TSC LoadMaterialLib -> `DB:>CHARACTERS>LIVERY_LIBS>TEST.TOTEMBITMAP`

The Icon in the Menu:

* Bitmap_Z

# Vehicle Liveries



# Menu Icons

