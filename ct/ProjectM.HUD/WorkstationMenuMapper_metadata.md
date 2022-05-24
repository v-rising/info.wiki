Type: ProjectM.UI.WorkstationMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.WorkstationMenuMapper/<>c__DisplayClass18_0
		ProjectM.UI.WorkstationMenuMapper/<>c__DisplayClass20_0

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

	Field: _WorkstationSubMenu
		Type: ProjectM.UI.WorkstationSubMenu
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _WorkstationSubMenuEntity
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

	Field: _WorkstationContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _WorkstationMenu
		Type: ProjectM.UI.WorkstationMenu
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A627C0
		Ram Offset 0x181a639c0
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
		File Offset 0x01A62E00
		Ram Offset 0x181a64000
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A633F0
		Ram Offset 0x181a645f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A63680
		Ram Offset 0x181a64880
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A637A0
		Ram Offset 0x181a649a0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A63B40
		Ram Offset 0x181a64d40
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A63C00
		Ram Offset 0x181a64e00
		Virtual Method Slot: 13

	Method: GetServantText:
		Accessibility: Private
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x01A62D10
		Ram Offset 0x181a63f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantType
			Type: ProjectM.ServantType
			Default Value: 
	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01A62AF0
		Ram Offset 0x181a63cf0
		Virtual Method Slot: 65535

	Method: GetTargetInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x01A62DA0
		Ram Offset 0x181a63fa0
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01A62990
		Ram Offset 0x181a63b90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A64BF0
		Ram Offset 0x181a65df0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_0:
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
			Type: ProjectM.UI.WorkstationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__16_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A63E40
		Ram Offset 0x181a65040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: workstationMenu
			Type: ProjectM.UI.WorkstationMenu
			Default Value: 
	Method: <OnStartRunning>b__16_4:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01A649D0
		Ram Offset 0x181a65bd0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_5:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A64950
		Ram Offset 0x181a65b50
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A64990
		Ram Offset 0x181a65b90
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A649F0
		Ram Offset 0x181a65bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__16_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A64AA0
		Ram Offset 0x181a65ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__16_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A64B40
		Ram Offset 0x181a65d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__16_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A64BB0
		Ram Offset 0x181a65db0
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
