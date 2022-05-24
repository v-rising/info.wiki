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
		File Offset 0x005D64B0
		Ram Offset 0x1805d70b0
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
		File Offset 0x005D6910
		Ram Offset 0x1805d7510
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005D69F0
		Ram Offset 0x1805d75f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005D6BC0
		Ram Offset 0x1805d77c0
		Virtual Method Slot: 9

	Method: Button_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005D6C70
		Ram Offset 0x1805d7870
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005D6E00
		Ram Offset 0x1805d7a00
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005D6E30
		Ram Offset 0x1805d7a30
		Virtual Method Slot: 13

	Method: ShowTooltip:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x005D6F80
		Ram Offset 0x1805d7b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hoveredUnlock
			Type: ResearchEntry
			Default Value: 
	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005D66F0
		Ram Offset 0x1805d72f0
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005D6590
		Ram Offset 0x1805d7190
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D87A0
		Ram Offset 0x1805d93a0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__11_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005D7FC0
		Ram Offset 0x1805d8bc0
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
		File Offset 0x005D83C0
		Ram Offset 0x1805d8fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnUpdate>b__13_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005D8450
		Ram Offset 0x1805d9050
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
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
