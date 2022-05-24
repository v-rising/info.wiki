Type: ProjectM.UI.ServantCoffinstationMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.ServantCoffinstationMenuMapper/<>c__DisplayClass21_0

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

	Field: _InventorySubMenu
		Type: ProjectM.UI.InventorySubMenu
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _InventorySubMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _ServantCoffinstationSubMenu
		Type: ProjectM.UI.ServantCoffinstationSubMenu
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _ServantCoffinstationSubMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _InteractBuff
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _GetItemDatasQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _InputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0x98
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030AFD60
		Ram Offset 0x1830b0f60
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
		File Offset 0x030B01D0
		Ram Offset 0x1830b13d0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030B0340
		Ram Offset 0x1830b1540
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030B05D0
		Ram Offset 0x1830b17d0
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030B06F0
		Ram Offset 0x1830b18f0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030B0980
		Ram Offset 0x1830b1b80
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030B0A40
		Ram Offset 0x1830b1c40
		Virtual Method Slot: 13

	Method: GetTargetInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x030B0170
		Ram Offset 0x1830b1370
		Virtual Method Slot: 65535

	Method: GetLocalPlayerInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x030AFD80
		Ram Offset 0x1830b0f80
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x030AFDF0
		Ram Offset 0x1830b0ff0
		Virtual Method Slot: 65535

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x030AFF50
		Ram Offset 0x1830b1150
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030B1660
		Ram Offset 0x1830b2860
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__15_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02741520
		Ram Offset 0x182742720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: initData
			Type: ProjectM.UI.ServantCoffinstationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__15_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B0B80
		Ram Offset 0x1830b1d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: servantStation
			Type: ProjectM.UI.ServantCoffinstationMenu
			Default Value: 
	Method: <OnStartRunning>b__15_3:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01A649D0
		Ram Offset 0x181a65bd0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__15_4:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00C71E60
		Ram Offset 0x180c73060
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__15_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B12F0
		Ram Offset 0x1830b24f0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__17_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B1330
		Ram Offset 0x1830b2530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.ServantCoffinstationMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
