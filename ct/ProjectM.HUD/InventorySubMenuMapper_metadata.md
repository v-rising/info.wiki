Type: ProjectM.UI.InventorySubMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:

	Nested Types:
		ProjectM.UI.InventorySubMenuMapper/InventoryTarget
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_1
		ProjectM.UI.InventorySubMenuMapper/<>c

	Static Field: VBloodAbilityTypes
		Type: System.Collections.Generic.List`1<ProjectM.AbilityTypeEnum>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _SoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ItemSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ArmorSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _GrimoireSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _CloakSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _HeadSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _AttributeDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _UnlockedRecipes
		Type: Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _RecipesDatas
		Type: System.Collections.Generic.List`1<WorkstationRecipeGridSelectionEntry/Data>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _CachedRecipeRequirements
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _VBloodAbilityEntriesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _VBloodSelectAbilityEntriesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _VBloodShapeshiftEntriesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _VBloodPowerEntriesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodPowerEntry/Data>
		Offset in Defining Type: 0xD0
		Has Default: False

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F7A50
		Ram Offset 0x1823f8c50
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 7

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F7750
		Ram Offset 0x1823f8950
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F7A10
		Ram Offset 0x1823f8c10
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023F7B90
		Ram Offset 0x1823f8d90
		Virtual Method Slot: 13

	Method: GetItemCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x023F72C0
		Ram Offset 0x1823f84c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemSlotDatas
			Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
			Default Value: 
	Method: GetLocalPlayerInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x023F74C0
		Ram Offset 0x1823f86c0
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x023F7530
		Ram Offset 0x1823f8730
		Virtual Method Slot: 65535

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x023F7690
		Ram Offset 0x1823f8890
		Virtual Method Slot: 65535

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x023F8000
		Ram Offset 0x1823f9200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023F8360
		Ram Offset 0x1823f9560
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023F8280
		Ram Offset 0x1823f9480
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__20_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023F8130
		Ram Offset 0x1823f9330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.InventorySubMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
