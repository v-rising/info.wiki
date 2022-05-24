Type: ProjectM.AchievementSubTaskData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: TaskTitle
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EntityCategory
		Type: ProjectM.EntityCategory
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PrefabReference
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TechReference
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RequiredCompletedCount
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ConditionId
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ProgressType
		Type: ProjectM.AchievementProgressType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ProgressLinkType
		Type: ProjectM.AchievementProgressLinkType
		Offset in Defining Type: 0x29
		Has Default: False
