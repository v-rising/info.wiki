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
		File Offset 0x03B66700
		Ram Offset 0x183b67900
		Virtual Method Slot: 65535

	Method: SetHideHUD:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B670A0
		Ram Offset 0x183b682a0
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
		File Offset 0x03B665C0
		Ram Offset 0x183b677c0
		Virtual Method Slot: 65535

	Method: SetHideCharacterHUDs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B66A60
		Ram Offset 0x183b67c60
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
		File Offset 0x03B667E0
		Ram Offset 0x183b679e0
		Virtual Method Slot: 65535

	Method: SetHideMinimap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B67460
		Ram Offset 0x183b68660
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
		File Offset 0x03B66680
		Ram Offset 0x183b67880
		Virtual Method Slot: 65535

	Method: SetHideEdgeIcons:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B66E20
		Ram Offset 0x183b68020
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
		File Offset 0x03B66580
		Ram Offset 0x183b67780
		Virtual Method Slot: 65535

	Method: SetHideAchievements:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B66920
		Ram Offset 0x183b67b20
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
		File Offset 0x03B66600
		Ram Offset 0x183b67800
		Virtual Method Slot: 65535

	Method: SetHideClan:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B66BA0
		Ram Offset 0x183b67da0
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
		File Offset 0x03B66820
		Ram Offset 0x183b67a20
		Virtual Method Slot: 65535

	Method: SetHideReplay:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B675A0
		Ram Offset 0x183b687a0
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
		File Offset 0x03B66860
		Ram Offset 0x183b67a60
		Virtual Method Slot: 65535

	Method: SetHideSCT:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B676E0
		Ram Offset 0x183b688e0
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
		File Offset 0x03B67CA0
		Ram Offset 0x183b68ea0
		Virtual Method Slot: 65535

	Method: GetHideLogs:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03B66740
		Ram Offset 0x183b67940
		Virtual Method Slot: 65535

	Method: SetHideLogs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B671E0
		Ram Offset 0x183b683e0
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
		File Offset 0x03B667A0
		Ram Offset 0x183b679a0
		Virtual Method Slot: 65535

	Method: SetHideMenuLinks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B67320
		Ram Offset 0x183b68520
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
		File Offset 0x03B668E0
		Ram Offset 0x183b67ae0
		Virtual Method Slot: 65535

	Method: SetHideWakeupMenu:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B67960
		Ram Offset 0x183b68b60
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
		File Offset 0x03B668A0
		Ram Offset 0x183b67aa0
		Virtual Method Slot: 65535

	Method: SetHideVersionData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B67820
		Ram Offset 0x183b68a20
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
		File Offset 0x03B666C0
		Ram Offset 0x183b678c0
		Virtual Method Slot: 65535

	Method: SetHideHUDMenus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B66F60
		Ram Offset 0x183b68160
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
		File Offset 0x03B66640
		Ram Offset 0x183b67840
		Virtual Method Slot: 65535

	Method: SetHideCursor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B66CE0
		Ram Offset 0x183b67ee0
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
		File Offset 0x03B67AA0
		Ram Offset 0x183b68ca0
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