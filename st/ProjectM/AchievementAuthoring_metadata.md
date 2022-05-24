Type: ProjectM.AchievementAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: JournalCategory
		Type: ProjectM.JournalCategoryType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: JournalTooltip
		Type: ProjectM.JournalTooltipAsset
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Quest
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Flavor
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RewardPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x48
		Has Default: False

	Field: OverrideRewardText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x50
		Has Default: False

	Field: AchievementSubTasks
		Type: ProjectM.AchievementSubTaskAuthoring[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: DependencyPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <PrefabGuidComponent>k__BackingField
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <ID>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x78
		Has Default: False

	Method: get_PrefabGuidComponent:
		Accessibility: Public
		Return Type: ProjectM.PrefabGuidComponent
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 65535

	Method: set_PrefabGuidComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x014E88B0
		Ram Offset 0x1814e94b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.PrefabGuidComponent
			Default Value: 
	Method: get_ID:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x019F57C0
		Ram Offset 0x1819f63c0
		Virtual Method Slot: 65535

	Method: set_ID:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019F57D0
		Ram Offset 0x1819f63d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04948BB0
		Ram Offset 0x1849497b0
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
