Type: ProjectM.UI.OpenHUDMenuSystem:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:

	Nested Types:
		ProjectM.UI.OpenHUDMenuSystem/<>c__DisplayClass9_0

	Field: <CurrentMenuType>k__BackingField
		Type: ProjectM.UI.HUDMenuType
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CachedHUDMenus
		Type: System.Collections.Generic.Dictionary`2<ProjectM.UI.HUDMenuType,ProjectM.UI.HUDMenu>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CurrentMenu
		Type: ProjectM.UI.HUDMenu
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CurrentMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_CurrentMenuType:
		Accessibility: Public
		Return Type: ProjectM.UI.HUDMenuType
		File Offset 0x00830E00
		Ram Offset 0x180831a00
		Virtual Method Slot: 65535

	Method: set_CurrentMenuType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00830E10
		Ram Offset 0x180831a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.HUDMenuType
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00830900
		Ram Offset 0x180831500
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x008309E0
		Ram Offset 0x1808315e0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00830D80
		Ram Offset 0x180831980
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
