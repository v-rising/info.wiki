Type: ProjectM.Gameplay.Scripting.BouncingProjectileData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: ProjectilePrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: DelayBuffPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: CurrentBounce
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: MaxBounces
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: TargetFilterConditionId
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: BounceRadius
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: BounceRadiusModifierPerBounce
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DamageModifierPerBounce
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: HealModifierPerBounce
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DelayTime
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ConditionTargetPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TieBreakerType
		Type: ProjectM.Gameplay.Scripting.TieBreakerType
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TieBreakerValue
		Type: ProjectM.Gameplay.Scripting.TieBreakerValue
		Offset in Defining Type: 0x31
		Has Default: False

	Field: OnlyHitTargetsOnce
		Type: System.Boolean
		Offset in Defining Type: 0x32
		Has Default: False

	Field: BounceIfDelayTargetDies
		Type: System.Boolean
		Offset in Defining Type: 0x33
		Has Default: False
