Type: ProjectM.Gameplay.Scripting.BouncingProjectileData_Editor:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: TargetFilterCondition
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxBounces
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: BounceRadius
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: OnlyHitTargetsOnce
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DamageModifierPerBounce
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: HealModifierPerBounce
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BounceRadiusModifierPerBounce
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: TieBreakerType
		Type: ProjectM.Gameplay.Scripting.TieBreakerType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TieBreakerValue
		Type: ProjectM.Gameplay.Scripting.TieBreakerValue
		Offset in Defining Type: 0x21
		Has Default: False

	Field: ProjectilePrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DelayBuffPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: DelayTime
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: BounceIfDelayTargetDies
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: ProjectM.Gameplay.Scripting.BouncingProjectileData
		File Offset 0x00D39B30
		Ram Offset 0x180d3a730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: overrideProjectile
			Type: ProjectM.PrefabGUID
			Default Value: 