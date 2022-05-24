Type: ProjectM.UI.SalvagestationMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.SalvagestationMenuMapper/<>c__DisplayClass24_0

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

	Field: _SalvagestationSubMenu
		Type: ProjectM.UI.SalvagestationSubMenu
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _SalvagestationSubMenuEntity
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

	Field: _SalvageList
		Type: System.Collections.Generic.List`1<CostData>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _SalvageStationContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F24400
		Ram Offset 0x180f25000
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
		File Offset 0x00F24C90
		Ram Offset 0x180f25890
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F24F10
		Ram Offset 0x180f25b10
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F25230
		Ram Offset 0x180f25e30
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F25350
		Ram Offset 0x180f25f50
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F25650
		Ram Offset 0x180f26250
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F25710
		Ram Offset 0x180f26310
		Virtual Method Slot: 13

	Method: GetInputInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x00F24560
		Ram Offset 0x180f25160
		Virtual Method Slot: 65535

	Method: GetOutputInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x00F24A70
		Ram Offset 0x180f25670
		Virtual Method Slot: 65535

	Method: GetServantText:
		Accessibility: Private
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x00F24C00
		Ram Offset 0x180f25800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantType
			Type: ProjectM.ServantType
			Default Value: 
	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00F246F0
		Ram Offset 0x180f252f0
		Virtual Method Slot: 65535

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00F24850
		Ram Offset 0x180f25450
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F27EA0
		Ram Offset 0x180f28aa0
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
			Type: ProjectM.UI.SalvagestationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__17_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F25B00
		Ram Offset 0x180f26700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: salvagestationMenu
			Type: ProjectM.UI.SalvagestationMenu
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
		File Offset 0x00F268A0
		Ram Offset 0x180f274a0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F26730
		Ram Offset 0x180f27330
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F26860
		Ram Offset 0x180f27460
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F269D0
		Ram Offset 0x180f275d0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F26A50
		Ram Offset 0x180f27650
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F26AD0
		Ram Offset 0x180f276d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F26C40
		Ram Offset 0x180f27840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_10:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F25850
		Ram Offset 0x180f26450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_11:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F259C0
		Ram Offset 0x180f265c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnUpdate>b__19_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F26D80
		Ram Offset 0x180f27980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.SalvagestationMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
