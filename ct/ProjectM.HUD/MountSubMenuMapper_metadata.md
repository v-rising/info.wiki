Type: ProjectM.UI.MountSubMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:

	Nested Types:
		ProjectM.UI.MountSubMenuMapper/MountMenuTarget
		ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass7_0
		ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass12_0

	Field: _SoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ItemSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _PrevContainerTag
		Type: System.String
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E069C0
		Ram Offset 0x181e07bc0
		Virtual Method Slot: 6

	Method: SetRandomHorseName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E06D20
		Ram Offset 0x181e07f20
		Virtual Method Slot: 65535

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 7

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E068C0
		Ram Offset 0x181e07ac0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E06B40
		Ram Offset 0x181e07d40
		Virtual Method Slot: 13

	Method: GetGradiantColor:
		Accessibility: Private
		Return Type: UnityEngine.Color
		File Offset 0x01E06730
		Ram Offset 0x181e07930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: valueSpan
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: GetTargetInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x01E06860
		Ram Offset 0x181e07a60
		Virtual Method Slot: 65535

	Method: GetTargetFeedableInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x01E06790
		Ram Offset 0x181e07990
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E07680
		Ram Offset 0x181e08880
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__7_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E06E60
		Ram Offset 0x181e08060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.MountSubMenu
			Default Value: 
	Method: <SetRandomHorseName>b__8_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E07520
		Ram Offset 0x181e08720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.MountSubMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
