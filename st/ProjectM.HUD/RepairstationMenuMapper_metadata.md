Type: ProjectM.UI.RepairstationMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.RepairstationMenuMapper/<>c__DisplayClass19_0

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

	Field: _RepairstationSubMenu
		Type: ProjectM.UI.RepairstationSubMenu
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _RepairstationSubMenuEntity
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

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _RepairstationContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F13750
		Ram Offset 0x180f14350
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
		File Offset 0x00F13CA0
		Ram Offset 0x180f148a0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F13DF0
		Ram Offset 0x180f149f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F140C0
		Ram Offset 0x180f14cc0
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F141E0
		Ram Offset 0x180f14de0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F14470
		Ram Offset 0x180f15070
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F14530
		Ram Offset 0x180f15130
		Virtual Method Slot: 13

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00F13A20
		Ram Offset 0x180f14620
		Virtual Method Slot: 65535

	Method: GetTargetInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x00F13C40
		Ram Offset 0x180f14840
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00F138C0
		Ram Offset 0x180f144c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F15900
		Ram Offset 0x180f16500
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
			Type: ProjectM.UI.RepairstationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__16_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F14670
		Ram Offset 0x180f15270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: repairstationMenu
			Type: ProjectM.UI.RepairstationMenu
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
		File Offset 0x00F150D0
		Ram Offset 0x180f15cd0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F15110
		Ram Offset 0x180f15d10
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F15150
		Ram Offset 0x180f15d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__16_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F151C0
		Ram Offset 0x180f15dc0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F151F0
		Ram Offset 0x180f15df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.RepairstationMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
