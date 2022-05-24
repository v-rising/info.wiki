Type: ProjectM.UI.ContainerMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.ContainerMenuMapper/<>c__DisplayClass23_0
		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData
		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit
		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InitMenuQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _GetItemDatasQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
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

	Field: _ContainerSubMenu
		Type: ProjectM.UI.InventorySubMenu
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _ContainerSubMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _SalvageList
		Type: System.Collections.Generic.List`1<CostData>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _InteractBuff
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _ContainerContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _PrevContainerTag
		Type: System.String
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>ContainerMenuInitData_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>ContainerMenuInitData_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>ContainerMenuInit_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>ContainerMenuInit_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029A9F60
		Ram Offset 0x1829ab160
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
		File Offset 0x029AA1A0
		Ram Offset 0x1829ab3a0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029AAAB0
		Ram Offset 0x1829abcb0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029AADC0
		Ram Offset 0x1829abfc0
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029AAF00
		Ram Offset 0x1829ac100
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029AB350
		Ram Offset 0x1829ac550
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029AB400
		Ram Offset 0x1829ac600
		Virtual Method Slot: 13

	Method: GetTargetInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x029AA140
		Ram Offset 0x1829ab340
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029AD860
		Ram Offset 0x1829aea60
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029AB9C0
		Ram Offset 0x1829acbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: initData
			Type: ProjectM.UI.ContainerMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__21_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029AC230
		Ram Offset 0x1829ad430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: container
			Type: ProjectM.UI.ContainerMenu
			Default Value: 
	Method: <OnStartRunning>b__21_4:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x029AD390
		Ram Offset 0x1829ae590
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_5:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x029AD3B0
		Ram Offset 0x1829ae5b0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_6:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00C82C00
		Ram Offset 0x180c83e00
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029AD310
		Ram Offset 0x1829ae510
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029AD350
		Ram Offset 0x1829ae550
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029AD3D0
		Ram Offset 0x1829ae5d0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029AD3D0
		Ram Offset 0x1829ae5d0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029AD400
		Ram Offset 0x1829ae600
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_10:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029AB9E0
		Ram Offset 0x1829acbe0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_11:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029ABA10
		Ram Offset 0x1829acc10
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_12:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029ABBF0
		Ram Offset 0x1829acdf0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_13:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029ABE30
		Ram Offset 0x1829ad030
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_14:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029ABED0
		Ram Offset 0x1829ad0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.String
			Default Value: 
	Method: <OnStartRunning>b__21_15:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029AC0A0
		Ram Offset 0x1829ad2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.String
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x029AA620
		Ram Offset 0x1829ab820
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForContainerMenuInitData_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029AD440
		Ram Offset 0x1829ae640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForContainerMenuInit_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029AD5A0
		Ram Offset 0x1829ae7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029AD700
		Ram Offset 0x1829ae900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 