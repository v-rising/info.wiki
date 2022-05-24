Type: ProjectM.UI.DisableUISettings:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.UI.DisableUISettings/SetSettingDelegate
		ProjectM.UI.DisableUISettings/<>c

	Static Field: ID_HUD
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.hud

	Static Field: ID_CharacterHUDs
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.characterhuds

	Static Field: ID_Minimap
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.minimap

	Static Field: ID_EdgeIcons
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.edgeicons

	Static Field: ID_Achievements
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.achievements

	Static Field: ID_Clan
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.clan

	Static Field: ID_Replay
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.replay

	Static Field: ID_SCT
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.sct

	Static Field: ID_Logs
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.logs

	Static Field: ID_MenuLinks
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.menulinks

	Static Field: ID_WakeupMenu
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.wakeupmenu

	Static Field: ID_VersionData
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.versiondata

	Static Field: ID_HUDMenus
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.hudmenus.v2

	Static Field: ID_Cursor
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ui.disable.cursor

	Method: GetHideHUD:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02002570
		Ram Offset 0x182003170
		Virtual Method Slot: 65535

	Method: SetHideHUD:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02002F10
		Ram Offset 0x182003b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideCharacterHUDs:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02002430
		Ram Offset 0x182003030
		Virtual Method Slot: 65535

	Method: SetHideCharacterHUDs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020028D0
		Ram Offset 0x1820034d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideMinimap:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02002650
		Ram Offset 0x182003250
		Virtual Method Slot: 65535

	Method: SetHideMinimap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020032D0
		Ram Offset 0x182003ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideEdgeIcons:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020024F0
		Ram Offset 0x1820030f0
		Virtual Method Slot: 65535

	Method: SetHideEdgeIcons:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02002C90
		Ram Offset 0x182003890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideAchievements:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020023F0
		Ram Offset 0x182002ff0
		Virtual Method Slot: 65535

	Method: SetHideAchievements:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02002790
		Ram Offset 0x182003390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideClan:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02002470
		Ram Offset 0x182003070
		Virtual Method Slot: 65535

	Method: SetHideClan:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02002A10
		Ram Offset 0x182003610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideReplay:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02002690
		Ram Offset 0x182003290
		Virtual Method Slot: 65535

	Method: SetHideReplay:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02003410
		Ram Offset 0x182004010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideSCT:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020026D0
		Ram Offset 0x1820032d0
		Virtual Method Slot: 65535

	Method: SetHideSCT:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02003550
		Ram Offset 0x182004150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: get_HideLogsDefaultValue:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02003B10
		Ram Offset 0x182004710
		Virtual Method Slot: 65535

	Method: GetHideLogs:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020025B0
		Ram Offset 0x1820031b0
		Virtual Method Slot: 65535

	Method: SetHideLogs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02003050
		Ram Offset 0x182003c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideMenuLinks:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02002610
		Ram Offset 0x182003210
		Virtual Method Slot: 65535

	Method: SetHideMenuLinks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02003190
		Ram Offset 0x182003d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideWakeupMenu:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02002750
		Ram Offset 0x182003350
		Virtual Method Slot: 65535

	Method: SetHideWakeupMenu:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020037D0
		Ram Offset 0x1820043d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideVersionData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02002710
		Ram Offset 0x182003310
		Virtual Method Slot: 65535

	Method: SetHideVersionData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02003690
		Ram Offset 0x182004290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideHUDMenus:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02002530
		Ram Offset 0x182003130
		Virtual Method Slot: 65535

	Method: SetHideHUDMenus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02002DD0
		Ram Offset 0x1820039d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: GetHideCursor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020024B0
		Ram Offset 0x1820030b0
		Virtual Method Slot: 65535

	Method: SetHideCursor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02002B50
		Ram Offset 0x182003750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
	Method: SetSetting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02003910
		Ram Offset 0x182004510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: disableConfigString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: newValue
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: clientWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 3:
			Name: setSetting
			Type: ProjectM.UI.DisableUISettings/SetSettingDelegate
			Default Value: 