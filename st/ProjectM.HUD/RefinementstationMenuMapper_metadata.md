Type: ProjectM.UI.RefinementstationMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.RefinementstationMenuMapper/<>c__DisplayClass19_0
		ProjectM.UI.RefinementstationMenuMapper/<>c__DisplayClass24_0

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

	Field: _RefinementstationSubMenu
		Type: ProjectM.UI.RefinementstationSubMenu
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _RefinementstationSubMenuEntity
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

	Field: _RecipeRequirements
		Type: System.Collections.Generic.List`1<CostData>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _RefinementStationContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F90A20
		Ram Offset 0x180f91620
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
		File Offset 0x00F91280
		Ram Offset 0x180f91e80
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F91400
		Ram Offset 0x180f92000
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F91720
		Ram Offset 0x180f92320
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F91840
		Ram Offset 0x180f92440
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F91B60
		Ram Offset 0x180f92760
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F91C20
		Ram Offset 0x180f92820
		Virtual Method Slot: 13

	Method: GetInputInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x00F90B50
		Ram Offset 0x180f91750
		Virtual Method Slot: 65535

	Method: GetOutputInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x00F91060
		Ram Offset 0x180f91c60
		Virtual Method Slot: 65535

	Method: GetServantText:
		Accessibility: Private
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x00F911F0
		Ram Offset 0x180f91df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantType
			Type: ProjectM.ServantType
			Default Value: 
	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00F90CE0
		Ram Offset 0x180f918e0
		Virtual Method Slot: 65535

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00F90E40
		Ram Offset 0x180f91a40
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F93340
		Ram Offset 0x180f93f40
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_0:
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
			Type: ProjectM.UI.RefinementstationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__17_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F920C0
		Ram Offset 0x180f92cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: refinementstationMenu
			Type: ProjectM.UI.RefinementstationMenu
			Default Value: 
	Method: <OnStartRunning>b__17_4:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005DC500
		Ram Offset 0x1805dd100
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_5:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00F92E60
		Ram Offset 0x180f93a60
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F92CF0
		Ram Offset 0x180f938f0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F92E20
		Ram Offset 0x180f93a20
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F92F90
		Ram Offset 0x180f93b90
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F93010
		Ram Offset 0x180f93c10
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F93090
		Ram Offset 0x180f93c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F93200
		Ram Offset 0x180f93e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_10:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F91E10
		Ram Offset 0x180f92a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_11:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F91F80
		Ram Offset 0x180f92b80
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
