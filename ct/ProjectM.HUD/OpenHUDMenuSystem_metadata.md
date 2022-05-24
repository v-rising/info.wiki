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
		File Offset 0x00C76AB0
		Ram Offset 0x180c77cb0
		Virtual Method Slot: 65535

	Method: set_CurrentMenuType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC8780
		Ram Offset 0x180cc9980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.HUDMenuType
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E0CD50
		Ram Offset 0x181e0df50
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E0CE30
		Ram Offset 0x181e0e030
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0D1D0
		Ram Offset 0x181e0e3d0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
