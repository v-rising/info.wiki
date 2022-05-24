Type: ProjectM.SpawnMinionOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.SpawnMinionOnGameplayEventAuthoring/StatsOverrides_Editor
		ProjectM.SpawnMinionOnGameplayEventAuthoring/SpawnBuffElement_Editor

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MinionPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Location
		Type: ProjectM.SpawnMiniononGameplayEventLocation
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Rotation
		Type: ProjectM.SpawnMinionOnGameplayEventRotation
		Offset in Defining Type: 0x44
		Has Default: False

	Field: MinDistance
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: Count
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: EventTargetAggroBoost
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: IncludeInMinionCount
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: CanBeConsumed
		Type: System.Boolean
		Offset in Defining Type: 0x59
		Has Default: False

	Field: MasterDeathAction
		Type: ProjectM.MinionMasterDeathAction
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: TriggerMasterDeathActionOnDowned
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: MasterDeathActionBuff
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: SpawnSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x70
		Has Default: False

	Field: SpawnBuffs
		Type: ProjectM.SpawnMinionOnGameplayEventAuthoring/SpawnBuffElement_Editor[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: StatsOverrides
		Type: ProjectM.SpawnMinionOnGameplayEventAuthoring/StatsOverrides_Editor
		Offset in Defining Type: 0x80
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047E6640
		Ram Offset 0x1847e7240
		Virtual Method Slot: 9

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
		File Offset 0x047E69E0
		Ram Offset 0x1847e75e0
		Virtual Method Slot: 65535
