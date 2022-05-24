Type: ProjectM.UI.InventoryMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.InventoryMenuMapper/<>c__DisplayClass19_0
		ProjectM.UI.InventoryMenuMapper/<>c__DisplayClass21_0

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _InventorySubMenu
		Type: ProjectM.UI.InventorySubMenu
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _EmptySubMenu
		Type: ProjectM.UI.EmptySubMenu
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _MountSubMenu
		Type: ProjectM.UI.MountSubMenu
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _InventorySubMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _MountSubMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _GetItemDatasQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _UserActivityGridSystem
		Type: ProjectM.Network.UserActivityGridSystem
		Offset in Defining Type: 0x98
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023F5010
		Ram Offset 0x1823f6210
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
		File Offset 0x023F58E0
		Ram Offset 0x1823f6ae0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F5B20
		Ram Offset 0x1823f6d20
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F5DF0
		Ram Offset 0x1823f6ff0
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F5EA0
		Ram Offset 0x1823f70a0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F6040
		Ram Offset 0x1823f7240
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F60C0
		Ram Offset 0x1823f72c0
		Virtual Method Slot: 13

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x023F5120
		Ram Offset 0x1823f6320
		Virtual Method Slot: 65535

	Method: GetMountFeedInventory:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x023F5340
		Ram Offset 0x1823f6540
		Virtual Method Slot: 65535

	Method: GetMount:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x023F5480
		Ram Offset 0x1823f6680
		Virtual Method Slot: 65535

	Method: GetMountInventory:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x023F53F0
		Ram Offset 0x1823f65f0
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x023F5100
		Ram Offset 0x1823f6300
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023F6200
		Ram Offset 0x1823f7400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: inventoryMenu
			Type: ProjectM.UI.InventoryMenu
			Default Value: 
	Method: <OnStartRunning>b__16_2:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01A649D0
		Ram Offset 0x181a65bd0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023F6CB0
		Ram Offset 0x1823f7eb0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023F6CF0
		Ram Offset 0x1823f7ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.InventoryMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
