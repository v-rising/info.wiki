Type: ProjectM.UI.AltarstationSubMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:

	Nested Types:
		ProjectM.UI.AltarstationSubMenuMapper/WorkstationTarget
		ProjectM.UI.AltarstationSubMenuMapper/<>c__DisplayClass8_0

	Field: _BonusDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _AbilityDatas
		Type: System.Collections.Generic.List`1<AltarstationAbilityEntry/Data>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _RequirementDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.RequirementEntry/Data>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _InputDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0255BC20
		Ram Offset 0x18255ce20
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0255BE10
		Ram Offset 0x18255d010
		Virtual Method Slot: 13

	Method: RequirementsFulfilled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0255C1F0
		Ram Offset 0x18255d3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requirements
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AltarRequirementBuffer>
			Default Value: 
		Parameter 1:
			Name: resourceMultiplier
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0255C3D0
		Ram Offset 0x18255d5d0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
