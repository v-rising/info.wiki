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
		File Offset 0x027404E0
		Ram Offset 0x1827416e0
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
		File Offset 0x027409F0
		Ram Offset 0x182741bf0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: ResearchButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027413F0
		Ram Offset 0x1827425f0
		Virtual Method Slot: 65535

	Method: DiscoverButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02740260
		Ram Offset 0x182741460
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02740C20
		Ram Offset 0x182741e20
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02740DF0
		Ram Offset 0x182741ff0
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02740F10
		Ram Offset 0x182742110
		Virtual Method Slot: 6

	Method: OnResearchDisabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: GetActiveResearchGUID:
		Accessibility: Private
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02740290
		Ram Offset 0x182741490
		Virtual Method Slot: 65535

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027411F0
		Ram Offset 0x1827423f0
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027412B0
		Ram Offset 0x1827424b0
		Virtual Method Slot: 13

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02740770
		Ram Offset 0x182741970
		Virtual Method Slot: 65535

	Method: GetTargetInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x02740990
		Ram Offset 0x182741b90
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02740610
		Ram Offset 0x182741810
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02742F70
		Ram Offset 0x182744170
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02741520
		Ram Offset 0x182742720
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
		File Offset 0x02741590
		Ram Offset 0x182742790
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
		File Offset 0x01A649D0
		Ram Offset 0x181a65bd0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_4:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00C71E60
		Ram Offset 0x180c73060
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__16_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027423D0
		Ram Offset 0x1827435d0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__20_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02742410
		Ram Offset 0x182743610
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
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
