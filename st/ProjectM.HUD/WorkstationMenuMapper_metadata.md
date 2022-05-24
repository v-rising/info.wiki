Type: ProjectM.UI.WorkstationMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.WorkstationMenuMapper/<>c__DisplayClass18_0
		ProjectM.UI.WorkstationMenuMapper/<>c__DisplayClass20_0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _GetItemDatasQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _InventorySubMenu
		Type: ProjectM.UI.InventorySubMenu
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _InventorySubMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _WorkstationSubMenu
		Type: ProjectM.UI.WorkstationSubMenu
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _WorkstationSubMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _InteractBuff
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _WorkstationContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _WorkstationMenu
		Type: ProjectM.UI.WorkstationMenu
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA2F0
		Ram Offset 0x1805daef0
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
		File Offset 0x005DA930
		Ram Offset 0x1805db530
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005DAF20
		Ram Offset 0x1805dbb20
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005DB1B0
		Ram Offset 0x1805dbdb0
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005DB2D0
		Ram Offset 0x1805dbed0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005DB670
		Ram Offset 0x1805dc270
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005DB730
		Ram Offset 0x1805dc330
		Virtual Method Slot: 13

	Method: GetServantText:
		Accessibility: Private
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x005DA840
		Ram Offset 0x1805db440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantType
			Type: ProjectM.ServantType
			Default Value: 
	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005DA620
		Ram Offset 0x1805db220
		Virtual Method Slot: 65535

	Method: GetTargetInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x005DA8D0
		Ram Offset 0x1805db4d0
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005DA4C0
		Ram Offset 0x1805db0c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DC730
		Ram Offset 0x1805dd330
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005DB8F0
		Ram Offset 0x1805dc4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: initData
			Type: ProjectM.UI.WorkstationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__16_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005DB970
		Ram Offset 0x1805dc570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: workstationMenu
			Type: ProjectM.UI.WorkstationMenu
			Default Value: 
	Method: <OnStartRunning>b__16_4:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005DC500
		Ram Offset 0x1805dd100
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_5:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005DC480
		Ram Offset 0x1805dd080
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005DC4C0
		Ram Offset 0x1805dd0c0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005DC530
		Ram Offset 0x1805dd130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__16_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005DC5E0
		Ram Offset 0x1805dd1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__16_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005DC680
		Ram Offset 0x1805dd280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__16_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005DC6F0
		Ram Offset 0x1805dd2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
