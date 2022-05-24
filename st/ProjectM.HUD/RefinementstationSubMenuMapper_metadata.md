Type: ProjectM.UI.RefinementstationSubMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:

	Nested Types:
		ProjectM.UI.RefinementstationSubMenuMapper/RefinementstationTarget
		ProjectM.UI.RefinementstationSubMenuMapper/<>c__DisplayClass11_0

	Field: _BonusDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _RecipesDatas
		Type: System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _InputDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _OutputDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F11CF0
		Ram Offset 0x180f128f0
		Virtual Method Slot: 5

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F12240
		Ram Offset 0x180f12e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F11F20
		Ram Offset 0x180f12b20
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F12370
		Ram Offset 0x180f12f70
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
