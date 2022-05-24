Type: ProjectM.UI.CharacterCraftingSubMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:

	Nested Types:
		ProjectM.UI.CharacterCraftingSubMenuMapper/<>c__DisplayClass10_0
		ProjectM.UI.CharacterCraftingSubMenuMapper/<>c

	Field: _UnlockedRecipes
		Type: Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _RecipesDatas
		Type: System.Collections.Generic.List`1<WorkstationRecipeGridSelectionEntry/Data>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CachedRecipeRequirements
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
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

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00ED8A90
		Ram Offset 0x180ed9690
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00ED8CA0
		Ram Offset 0x180ed98a0
		Virtual Method Slot: 9

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00ED9080
		Ram Offset 0x180ed9c80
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
		File Offset 0x00ED8CE0
		Ram Offset 0x180ed98e0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED91B0
		Ram Offset 0x180ed9db0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
