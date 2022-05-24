Type: ProjectM.TechDataAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: NameKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DescriptionKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OverrideAbilitySource
		Type: ProjectM.AbilityGroupComponent
		Offset in Defining Type: 0x40
		Has Default: False

	Field: OverrideHUDData
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: UnlocksRecipes
		Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: UnlockBlueprints
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: UnlockAbilities
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodAbilityDataAuthoring>>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: UnlockShapeshift
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodShapeshiftDataAuthoring>>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: Cost
		Type: System.Collections.Generic.List`1<ProjectM.ItemCost>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: SharedCost
		Type: System.Collections.Generic.List`1<ProjectM.SharedItemRequirementAsset>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: TechRequirements
		Type: System.Collections.Generic.List`1<ProjectM.TechDataAsset>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: CraftDurationTimer
		Type: ProjectM.BasicTimerSettings
		Offset in Defining Type: 0x88
		Has Default: False

	Field: NeverShowQuestionmarkResearch
		Type: System.Boolean
		Offset in Defining Type: 0x90
		Has Default: False

	Field: HudSortingOrder
		Type: System.Int32
		Offset in Defining Type: 0x94
		Has Default: False

	Field: TechCateogry
		Type: ProjectM.TechCateogry
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02C29060
		Ram Offset 0x182c2a260
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02C29060
		Ram Offset 0x182c2a260
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C28320
		Ram Offset 0x182c29520
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
