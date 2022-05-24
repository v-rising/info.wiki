Type: ProjectM.UI.PrisonSubMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:

	Nested Types:
		ProjectM.UI.PrisonSubMenuMapper/PrisonTarget
		ProjectM.UI.PrisonSubMenuMapper/<>c__DisplayClass14_0
		ProjectM.UI.PrisonSubMenuMapper/<>c

	Field: _UnlockedRecipes
		Type: Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _BonusDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _RecipesDatas
		Type: System.Collections.Generic.List`1<WorkstationRecipeGridSelectionEntry/Data>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _OutputDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _CachedRecipeRequirements
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F8A8D0
		Ram Offset 0x180f8b4d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F8ABA0
		Ram Offset 0x180f8b7a0
		Virtual Method Slot: 9

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F8AF40
		Ram Offset 0x180f8bb40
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
		File Offset 0x00F8ABE0
		Ram Offset 0x180f8b7e0
		Virtual Method Slot: 13

	Method: UpdateHealth:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F8B070
		Ram Offset 0x180f8bc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menu
			Type: ProjectM.UI.PrisonSubMenu
			Default Value: 
		Parameter 1:
			Name: prisoner
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F8B1D0
		Ram Offset 0x180f8bdd0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
