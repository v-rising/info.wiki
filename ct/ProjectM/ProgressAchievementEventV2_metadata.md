Type: ProjectM.ProgressAchievementEventV2:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: PrefabReference
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: User
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ProgressType
		Type: ProjectM.AchievementProgressType
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ProgressSetType
		Type: ProjectM.AchievementProgressSetType
		Offset in Defining Type: 0x15
		Has Default: False

	Field: ProgressAmount
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False
