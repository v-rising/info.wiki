Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile/Server

	Field: SpellDamage
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ConsumeRadius
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ExplosionRadius
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UnitType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BuffType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ConsumeHitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ExplosionHitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x39
		Has Default: False

	Field: ExplosionSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Field: IsCharged
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ChargedBuffType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BuffDuration
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D455C0
		Ram Offset 0x180d461c0
		Virtual Method Slot: 7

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
		File Offset 0x00D45710
		Ram Offset 0x180d46310
		Virtual Method Slot: 65535
