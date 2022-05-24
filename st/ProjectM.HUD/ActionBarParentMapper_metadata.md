Type: ProjectM.UI.ActionBarParentMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.ActionBarParentMapper/<>c__DisplayClass11_0
		ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0

	Static Field: PLAYER_EQUIPMENT_SLOT_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 9

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _BuildMenuMapper
		Type: ProjectM.UI.BuildMenuMapper
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _GameplayInputSystem
		Type: ProjectM.GameplayInputSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _InitializedUI
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Entries
		Type: System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry/Data>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SlotHovered
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>TryUseSlot_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>TryUseSlot_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7CA90
		Ram Offset 0x180d7d690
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
		File Offset 0x00D7CAB0
		Ram Offset 0x180d7d6b0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: TryUseSlot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7D490
		Ram Offset 0x180d7e090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
	Method: TryStartBuildingFromInventoryItem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7D110
		Ram Offset 0x180d7dd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryToggleEquippable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7D1C0
		Ram Offset 0x180d7ddc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryUseItemAtSlot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7D460
		Ram Offset 0x180d7e060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D7CCC0
		Ram Offset 0x180d7d8c0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00830F50
		Ram Offset 0x180831b50
		Virtual Method Slot: 7

	Method: OnEntryRightClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7D0E0
		Ram Offset 0x180d7dce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnEntryBeginDragAction:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7CE40
		Ram Offset 0x180d7da40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnEntryEndDragAction:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7D030
		Ram Offset 0x180d7dc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D7D0F0
		Ram Offset 0x180d7dcf0
		Virtual Method Slot: 13

	Method: UpdateUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7DD80
		Ram Offset 0x180d7e980
		Virtual Method Slot: 65535

	Method: UpdateEntriesList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7D730
		Ram Offset 0x180d7e330
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E220
		Ram Offset 0x180d7ee20
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00D7CB30
		Ram Offset 0x180d7d730
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTryUseSlot_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D7D5D0
		Ram Offset 0x180d7e1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 