Type: ProjectM.UI.UseServantMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.UseServantMenuMapper/<>c__DisplayClass20_0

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

	Field: _ServantInventorySubMenu
		Type: ProjectM.UI.ServantInventorySubMenu
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _ServantInventorySubMenuEntity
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

	Field: _UseServantContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FD5900
		Ram Offset 0x180fd6500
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
		File Offset 0x00FD5DB0
		Ram Offset 0x180fd69b0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FD5F40
		Ram Offset 0x180fd6b40
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FD6210
		Ram Offset 0x180fd6e10
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FD6330
		Ram Offset 0x180fd6f30
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FD6680
		Ram Offset 0x180fd7280
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FD6740
		Ram Offset 0x180fd7340
		Virtual Method Slot: 13

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00FD5A30
		Ram Offset 0x180fd6630
		Virtual Method Slot: 65535

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00FD5B90
		Ram Offset 0x180fd6790
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FD8B00
		Ram Offset 0x180fd9700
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
			Type: ProjectM.UI.UseServantMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__16_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FD6880
		Ram Offset 0x180fd7480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.UseServantMenu
			Default Value: 
	Method: <OnStartRunning>b__16_3:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005DC500
		Ram Offset 0x1805dd100
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_4:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FD7240
		Ram Offset 0x180fd7e40
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_5:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005DC500
		Ram Offset 0x1805dd100
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_6:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FD7280
		Ram Offset 0x180fd7e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.UseServantMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
