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
		File Offset 0x00C71F30
		Ram Offset 0x180c73130
		Virtual Method Slot: 65535

	Method: set_SubTasks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C829D0
		Ram Offset 0x180c83bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.AchievementSubTaskEntryData[]
			Default Value: 
	Method: SetFromAuthoring:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E3E40
		Ram Offset 0x1822e5040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: authoring
			Type: ProjectM.AchievementAuthoring
			Default Value: 
	Method: SetFromVBloodStuff:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E4140
		Ram Offset 0x1822e5340
		Virtual Method Slot: 65535
