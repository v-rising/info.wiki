Type: ProjectM.UI.CharacterMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CurrentMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _PreviousTab
		Type: ProjectM.UI.CharacterMenuTab
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _CurrentTab
		Type: ProjectM.UI.CharacterMenuTab
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _CurrentTabInstance
		Type: ProjectM.UI.HUDMenu
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _CharacterMenu
		Type: ProjectM.UI.CharacterMenu
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _CachedTabs
		Type: System.Collections.Generic.Dictionary`2<ProjectM.UI.CharacterMenuTab,ProjectM.UI.HUDMenu>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _InputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0x70
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029996B0
		Ram Offset 0x18299a8b0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029997D0
		Ram Offset 0x18299a9d0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02999990
		Ram Offset 0x18299ab90
		Virtual Method Slot: 6

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029998E0
		Ram Offset 0x18299aae0
		Virtual Method Slot: 9

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02999B20
		Ram Offset 0x18299ad20
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02999B80
		Ram Offset 0x18299ad80
		Virtual Method Slot: 13

	Method: OnCharacterMenuDisabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02999730
		Ram Offset 0x18299a930
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0299A2F0
		Ram Offset 0x18299b4f0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__12_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299A270
		Ram Offset 0x18299b470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: initData
			Type: ProjectM.UI.CharacterMenu/InitData
			Default Value: 
	Method: <OnUpdate>b__15_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299A2B0
		Ram Offset 0x18299b4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.CharacterMenu
			Default Value: 
	Method: <OnUpdate>b__15_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299A2C0
		Ram Offset 0x18299b4c0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__15_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299A2D0
		Ram Offset 0x18299b4d0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__15_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299A2E0
		Ram Offset 0x18299b4e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
