Type: Script_BloodBuff_DamageReduction


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_DamageReduction
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.ModificationId physicalDamageReductionModificationId = this.PhysicalDamageReductionModificationId
		System.Single minDamageReduction = this.MinDamageReduction
		System.Single requiredBloodPercentage = this.RequiredBloodPercentage
		ProjectM.ModificationId spellDamageReductionModificationId = this.SpellDamageReductionModificationId
		minDamageReduction = local6

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.BloodBuff_DamageReduction_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_DamageReduction
	System.Void .ctor()

		base..ctor()
		return


