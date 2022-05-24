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
		File Offset 0x01692790
		Ram Offset 0x181693390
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
		File Offset 0x01692C00
		Ram Offset 0x181693800
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01692D70
		Ram Offset 0x181693970
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01693000
		Ram Offset 0x181693c00
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01693120
		Ram Offset 0x181693d20
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x016933B0
		Ram Offset 0x181693fb0
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01693470
		Ram Offset 0x181694070
		Virtual Method Slot: 13

	Method: GetTargetInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x01692BA0
		Ram Offset 0x1816937a0
		Virtual Method Slot: 65535

	Method: GetLocalPlayerInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x016927B0
		Ram Offset 0x1816933b0
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01692820
		Ram Offset 0x181693420
		Virtual Method Slot: 65535

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01692980
		Ram Offset 0x181693580
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01694090
		Ram Offset 0x181694c90
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__15_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F1A760
		Ram Offset 0x180f1b360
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
		File Offset 0x016935B0
		Ram Offset 0x1816941b0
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
		File Offset 0x005DC500
		Ram Offset 0x1805dd100
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__15_4:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x007E8060
		Ram Offset 0x1807e8c60
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__15_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01693D20
		Ram Offset 0x181694920
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__17_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01693D60
		Ram Offset 0x181694960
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
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
