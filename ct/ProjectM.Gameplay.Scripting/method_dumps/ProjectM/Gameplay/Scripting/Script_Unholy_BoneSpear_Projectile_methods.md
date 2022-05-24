Type: Script_Unholy_BoneSpear_Projectile


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single spellDamage = this.SpellDamage
		ulong local5 = 0
		ProjectM.PrefabGuidComponent unitType = this.UnitType
		System.Single consumeRadius = this.ConsumeRadius
		System.Single explosionRadius = this.ExplosionRadius

		System.Int32 guidHash = unitType.GuidHash
		ProjectM.PrefabGuidComponent buffType = this.BuffType

		System.Int32 guidHash2 = buffType.GuidHash
		ProjectM.Sequencer.SequenceField explosionSequence = this.ExplosionSequence
		ProjectM.Scripting.HitFilter consumeHitFilter = this.ConsumeHitFilter
		ProjectM.Scripting.HitFilter explosionHitFilter = this.ExplosionHitFilter

		ProjectM.SequenceGUID sequenceGUID = explosionSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent chargedBuffType = this.ChargedBuffType
		System.Boolean isCharged = this.IsCharged

		System.Int32 guidHash3 = chargedBuffType.GuidHash
		spellDamage = local23

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile
	System.Void .ctor()
		this.SpellDamage = 1
		this.ConsumeRadius = 1
		this.ExplosionRadius = 1

		base..ctor()
		return


