Type: ProjectM.UI.ResearchstationMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_0
		ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass16_1
		ProjectM.UI.ResearchstationMenuMapper/<>c__DisplayClass21_0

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

	Field: _ResearchstationSubMenu
		Type: ProjectM.UI.ResearchstationSubMenu
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _ResearchstationSubMenuEntity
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

	Field: _ReserachstationContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0x88
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F19720
		Ram Offset 0x180f1a320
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
		File Offset 0x00F19C30
		Ram Offset 0x180f1a830
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: ResearchButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F1A630
		Ram Offset 0x180f1b230
		Virtual Method Slot: 65535

	Method: DiscoverButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F194A0
		Ram Offset 0x180f1a0a0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F19E60
		Ram Offset 0x180f1aa60
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F1A030
		Ram Offset 0x180f1ac30
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F1A150
		Ram Offset 0x180f1ad50
		Virtual Method Slot: 6

	Method: OnResearchDisabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: GetActiveResearchGUID:
		Accessibility: Private
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00F194D0
		Ram Offset 0x180f1a0d0
		Virtual Method Slot: 65535

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F1A430
		Ram Offset 0x180f1b030
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F1A4F0
		Ram Offset 0x180f1b0f0
		Virtual Method Slot: 13

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00F199B0
		Ram Offset 0x180f1a5b0
		Virtual Method Slot: 65535

	Method: GetTargetInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x00F19BD0
		Ram Offset 0x180f1a7d0
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00F19850
		Ram Offset 0x180f1a450
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F1C1B0
		Ram Offset 0x180f1cdb0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_0:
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
			Type: ProjectM.UI.ResearchstationMenu/InitData
			Default Value: 
	Method: <OnStartRunning>b__16_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F1A7D0
		Ram Offset 0x180f1b3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: reserachstationMenu
			Type: ProjectM.UI.ResearchstationMenu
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
		File Offset 0x007E8060
		Ram Offset 0x1807e8c60
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F1B610
		Ram Offset 0x180f1c210
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__20_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F1B650
		Ram Offset 0x180f1c250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.ResearchstationMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
