Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SpellDamage
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ConsumeRadius
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ExplosionRadius
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: UnitType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: BuffType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ConsumeHitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ExplosionHitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x15
		Has Default: False

	Field: ExplosionSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: IsCharged
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ChargedBuffType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BuffDuration
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False
