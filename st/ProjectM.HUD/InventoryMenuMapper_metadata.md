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
		File Offset 0x00CC0030
		Ram Offset 0x180cc0c30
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
		File Offset 0x00CC0900
		Ram Offset 0x180cc1500
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CC0B40
		Ram Offset 0x180cc1740
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CC0E10
		Ram Offset 0x180cc1a10
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CC0EC0
		Ram Offset 0x180cc1ac0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CC1060
		Ram Offset 0x180cc1c60
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CC10E0
		Ram Offset 0x180cc1ce0
		Virtual Method Slot: 13

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00CC0140
		Ram Offset 0x180cc0d40
		Virtual Method Slot: 65535

	Method: GetMountFeedInventory:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00CC0360
		Ram Offset 0x180cc0f60
		Virtual Method Slot: 65535

	Method: GetMount:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00CC04A0
		Ram Offset 0x180cc10a0
		Virtual Method Slot: 65535

	Method: GetMountInventory:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00CC0410
		Ram Offset 0x180cc1010
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00CC0120
		Ram Offset 0x180cc0d20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC1220
		Ram Offset 0x180cc1e20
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
		File Offset 0x005DC500
		Ram Offset 0x1805dd100
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC1CD0
		Ram Offset 0x180cc28d0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC1D10
		Ram Offset 0x180cc2910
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
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
