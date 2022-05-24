Type: ProjectM.BloodConsumeSourceComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: UnitBloodType
		Type: ProjectM.UI.UnitBloodType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RandomizedBloodType
		Type: System.Collections.Generic.List`1<ProjectM.UI.UnitBloodType>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BloodQualityCruve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x28
		Has Default: False

	Field: FeedRadius
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RequiresDiscovering
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: VBloodAbilityRewards
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodAbilityDataAuthoring>>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: VBloodPassiveRewards
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.UI.VBloodPassiveDataAuthoring>>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: VBloodShapeshiftRewards
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.VBloodShapeshiftDataAuthoring>>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: VBloodTechRewards
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.TechDataAsset>>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: JournalCategory
		Type: ProjectM.JournalCategoryType
		Offset in Defining Type: 0x58
		Has Default: False

	Field: JournalTooltip
		Type: ProjectM.JournalTooltipAsset
		Offset in Defining Type: 0x60
		Has Default: False

	Field: QuestFlavorTextOverride
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x68
		Has Default: False

	Field: UnlockRewardSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x78
		Has Default: False

	Field: VBloodItem
		Type: ProjectM.WeakAssetReference`1<ProjectM.VBloodItemSourceComponent>
		Offset in Defining Type: 0x80
		Has Default: False

	Method: get_IsVBlood:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x047B9060
		Ram Offset 0x1847b9c60
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B8670
		Ram Offset 0x1847b9270
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B9000
		Ram Offset 0x1847b9c00
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
