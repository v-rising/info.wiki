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
		File Offset 0x0278D3B0
		Ram Offset 0x18278e5b0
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
		File Offset 0x0278DC10
		Ram Offset 0x18278ee10
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0278DD90
		Ram Offset 0x18278ef90
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0278E0B0
		Ram Offset 0x18278f2b0
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0278E1D0
		Ram Offset 0x18278f3d0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0278E4F0
		Ram Offset 0x18278f6f0
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0278E5B0
		Ram Offset 0x18278f7b0
		Virtual Method Slot: 13

	Method: GetInputInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x0278D4E0
		Ram Offset 0x18278e6e0
		Virtual Method Slot: 65535

	Method: GetOutputInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x0278D9F0
		Ram Offset 0x18278ebf0
		Virtual Method Slot: 65535

	Method: GetServantText:
		Accessibility: Private
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x0278DB80
		Ram Offset 0x18278ed80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantType
			Type: ProjectM.ServantType
			Default Value: 
	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0278D670
		Ram Offset 0x18278e870
		Virtual Method Slot: 65535

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0278D7D0
		Ram Offset 0x18278e9d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0278FCD0
		Ram Offset 0x182790ed0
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
			Type: ProjectM.UI.RefinementstationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__17_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278EA50
		Ram Offset 0x18278fc50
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
		File Offset 0x01A649D0
		Ram Offset 0x181a65bd0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_5:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0278F7F0
		Ram Offset 0x1827909f0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278F680
		Ram Offset 0x182790880
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278F7B0
		Ram Offset 0x1827909b0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278F920
		Ram Offset 0x182790b20
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278F9A0
		Ram Offset 0x182790ba0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278FA20
		Ram Offset 0x182790c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278FB90
		Ram Offset 0x182790d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_10:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278E7A0
		Ram Offset 0x18278f9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_11:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278E910
		Ram Offset 0x18278fb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
