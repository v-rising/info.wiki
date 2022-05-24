Type: ProjectM.AchievementEntryData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: AchievementGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Dependency
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RewardGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: JournalCategory
		Type: ProjectM.JournalCategoryType
		Offset in Defining Type: 0xC
		Has Default: False

	Field: TooltipSprite
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x10
		Has Default: False

	Field: TooltipText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Quest
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Flavor
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OverrideRewardText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Field: RequiredCompletedCount
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ID
		Type: System.Int32
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: <SubTasks>k__BackingField
		Type: ProjectM.AchievementSubTaskEntryData[]
		Offset in Defining Type: 0x60
		Has Default: False

	Method: get_SubTasks:
		Accessibility: Public
		Return Type: ProjectM.AchievementSubTaskEntryData[]
		File Offset 0x0010D680
		Ram Offset 0x18010e280
		Virtual Method Slot: 65535

	Method: set_SubTasks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E8B0
		Ram Offset 0x18087f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.AchievementSubTaskEntryData[]
			Default Value: 
	Method: SetFromAuthoring:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04948F10
		Ram Offset 0x184949b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: authoring
			Type: ProjectM.AchievementAuthoring
			Default Value: 
	Method: SetFromVBloodStuff:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04949210
		Ram Offset 0x184949e10
		Virtual Method Slot: 65535
