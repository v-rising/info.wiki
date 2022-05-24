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
		File Offset 0x0072F460
		Ram Offset 0x180730060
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
		File Offset 0x0072F930
		Ram Offset 0x180730530
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0072FB40
		Ram Offset 0x180730740
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0072FD10
		Ram Offset 0x180730910
		Virtual Method Slot: 9

	Method: Button_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0072F360
		Ram Offset 0x18072ff60
		Virtual Method Slot: 65535

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0072FDC0
		Ram Offset 0x1807309c0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00730050
		Ram Offset 0x180730c50
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00730110
		Ram Offset 0x180730d10
		Virtual Method Slot: 13

	Method: ShowTooltip:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00730260
		Ram Offset 0x180730e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hoveredUnlock
			Type: ResearchEntry
			Default Value: 
	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0072F710
		Ram Offset 0x180730310
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0072F5B0
		Ram Offset 0x1807301b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00731B20
		Ram Offset 0x180732720
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__13_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007312A0
		Ram Offset 0x180731ea0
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
		File Offset 0x00731310
		Ram Offset 0x180731f10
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
		File Offset 0x00731740
		Ram Offset 0x180732340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnUpdate>b__15_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007317D0
		Ram Offset 0x1807323d0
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
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
