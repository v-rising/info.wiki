Type: ProjectM.UI.VBloodPanelMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.VBloodPanelMenuMapper/<>c__DisplayClass15_0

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

	Field: _BloodAltarContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0x68
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E9A0
		Ram Offset 0x181a5fba0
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
		File Offset 0x01A5EE00
		Ram Offset 0x181a60000
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A5EEE0
		Ram Offset 0x181a600e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A5F0B0
		Ram Offset 0x181a602b0
		Virtual Method Slot: 9

	Method: Button_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A5F160
		Ram Offset 0x181a60360
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A5F2F0
		Ram Offset 0x181a604f0
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A5F320
		Ram Offset 0x181a60520
		Virtual Method Slot: 13

	Method: ShowTooltip:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01A5F470
		Ram Offset 0x181a60670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hoveredUnlock
			Type: ResearchEntry
			Default Value: 
	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01A5EBE0
		Ram Offset 0x181a5fde0
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01A5EA80
		Ram Offset 0x181a5fc80
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60C90
		Ram Offset 0x181a61e90
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__11_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A604B0
		Ram Offset 0x181a616b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: vBloodPanelMenu
			Type: ProjectM.UI.VBloodPanelMenu
			Default Value: 
	Method: <OnStartRunning>b__11_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A608B0
		Ram Offset 0x181a61ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnUpdate>b__13_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A60940
		Ram Offset 0x181a61b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.VBloodPanelMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
