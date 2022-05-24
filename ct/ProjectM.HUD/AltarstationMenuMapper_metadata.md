Type: ProjectM.UI.AltarstationMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.AltarstationMenuMapper/<>c__DisplayClass21_0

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

	Field: _AltarstationSubMenu
		Type: ProjectM.UI.AltarstationSubMenu
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _AltarstationSubMenuEntity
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

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _AltarstationContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02559860
		Ram Offset 0x18255aa60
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
		File Offset 0x02559DD0
		Ram Offset 0x18255afd0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02559F20
		Ram Offset 0x18255b120
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0255A230
		Ram Offset 0x18255b430
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0255A350
		Ram Offset 0x18255b550
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0255A5E0
		Ram Offset 0x18255b7e0
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0255A6A0
		Ram Offset 0x18255b8a0
		Virtual Method Slot: 13

	Method: GetTargetInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x02559D70
		Ram Offset 0x18255af70
		Virtual Method Slot: 65535

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02559B50
		Ram Offset 0x18255ad50
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x025599F0
		Ram Offset 0x18255abf0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0255BB80
		Ram Offset 0x18255cd80
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A63DC0
		Ram Offset 0x181a64fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: initData
			Type: ProjectM.UI.AltarstationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__17_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255A7E0
		Ram Offset 0x18255b9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: altarstationMenu
			Type: ProjectM.UI.AltarstationMenu
			Default Value: 
	Method: <OnStartRunning>b__17_4:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01A649D0
		Ram Offset 0x181a65bd0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_5:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255B150
		Ram Offset 0x18255c350
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255B190
		Ram Offset 0x18255c390
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255B1D0
		Ram Offset 0x18255c3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnUpdate>b__19_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255B240
		Ram Offset 0x18255c440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.AltarstationMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
