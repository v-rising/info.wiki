Type: ProjectM.UI.BloodAltarMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.BloodAltarMenuMapper/<>c__DisplayClass17_0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _BloodAltarSubMenu
		Type: ProjectM.UI.BloodAltarSubMenu
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _BloodAltarSubMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _InteractBuff
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _BloodAltarContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0x78
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0C80
		Ram Offset 0x181cb1e80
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
		File Offset 0x01CB1150
		Ram Offset 0x181cb2350
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB1360
		Ram Offset 0x181cb2560
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB1530
		Ram Offset 0x181cb2730
		Virtual Method Slot: 9

	Method: Button_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CB0B80
		Ram Offset 0x181cb1d80
		Virtual Method Slot: 65535

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB15E0
		Ram Offset 0x181cb27e0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB1870
		Ram Offset 0x181cb2a70
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB1930
		Ram Offset 0x181cb2b30
		Virtual Method Slot: 13

	Method: ShowTooltip:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CB1A80
		Ram Offset 0x181cb2c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hoveredUnlock
			Type: ResearchEntry
			Default Value: 
	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01CB0F30
		Ram Offset 0x181cb2130
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01CB0DD0
		Ram Offset 0x181cb1fd0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB3340
		Ram Offset 0x181cb4540
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__13_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CB2AC0
		Ram Offset 0x181cb3cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: initData
			Type: ProjectM.UI.BloodAltarMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__13_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CB2B30
		Ram Offset 0x181cb3d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: bloodAltarMenu
			Type: ProjectM.UI.BloodAltarMenu
			Default Value: 
	Method: <OnStartRunning>b__13_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CB2F60
		Ram Offset 0x181cb4160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnUpdate>b__15_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CB2FF0
		Ram Offset 0x181cb41f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.BloodAltarMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
