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
		File Offset 0x0274B1C0
		Ram Offset 0x18274c3c0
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
		File Offset 0x0274BA50
		Ram Offset 0x18274cc50
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0274BCD0
		Ram Offset 0x18274ced0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0274BFF0
		Ram Offset 0x18274d1f0
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0274C110
		Ram Offset 0x18274d310
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0274C410
		Ram Offset 0x18274d610
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0274C4D0
		Ram Offset 0x18274d6d0
		Virtual Method Slot: 13

	Method: GetInputInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x0274B320
		Ram Offset 0x18274c520
		Virtual Method Slot: 65535

	Method: GetOutputInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x0274B830
		Ram Offset 0x18274ca30
		Virtual Method Slot: 65535

	Method: GetServantText:
		Accessibility: Private
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x0274B9C0
		Ram Offset 0x18274cbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantType
			Type: ProjectM.ServantType
			Default Value: 
	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0274B4B0
		Ram Offset 0x18274c6b0
		Virtual Method Slot: 65535

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0274B610
		Ram Offset 0x18274c810
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0274EC60
		Ram Offset 0x18274fe60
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
			Type: ProjectM.UI.SalvagestationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__17_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0274C8C0
		Ram Offset 0x18274dac0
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
		File Offset 0x01A649D0
		Ram Offset 0x181a65bd0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_5:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0274D660
		Ram Offset 0x18274e860
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0274D4F0
		Ram Offset 0x18274e6f0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0274D620
		Ram Offset 0x18274e820
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0274D790
		Ram Offset 0x18274e990
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0274D810
		Ram Offset 0x18274ea10
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__17_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0274D890
		Ram Offset 0x18274ea90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0274DA00
		Ram Offset 0x18274ec00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_10:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0274C610
		Ram Offset 0x18274d810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__17_11:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0274C780
		Ram Offset 0x18274d980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnUpdate>b__19_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0274DB40
		Ram Offset 0x18274ed40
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
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
