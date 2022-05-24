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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x010F2850
		Ram Offset 0x1810f3450
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010F2970
		Ram Offset 0x1810f3570
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010F2B30
		Ram Offset 0x1810f3730
		Virtual Method Slot: 6

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010F2A80
		Ram Offset 0x1810f3680
		Virtual Method Slot: 9

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010F2CC0
		Ram Offset 0x1810f38c0
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010F2D20
		Ram Offset 0x1810f3920
		Virtual Method Slot: 13

	Method: OnCharacterMenuDisabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F28D0
		Ram Offset 0x1810f34d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010F3490
		Ram Offset 0x1810f4090
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__12_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F3410
		Ram Offset 0x1810f4010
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
		File Offset 0x010F3450
		Ram Offset 0x1810f4050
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
		File Offset 0x010F3460
		Ram Offset 0x1810f4060
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__15_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F3470
		Ram Offset 0x1810f4070
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__15_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010F3480
		Ram Offset 0x1810f4080
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
