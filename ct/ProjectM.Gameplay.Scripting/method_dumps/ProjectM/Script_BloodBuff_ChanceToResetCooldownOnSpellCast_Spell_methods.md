Type: Script_BloodBuff_ChanceToResetCooldownOnSpellCast_Spell


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_ChanceToResetCooldownOnSpellCast_Spell
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField triggerSequence = this.TriggerSequence
		System.Single chance = this.Chance
		StunLocalization.LocalizationKey localizationKey = this.SCT

		ProjectM.SequenceGUID sequenceGUID = triggerSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.BloodBuffScript_ChanceToResetCooldown>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_ChanceToResetCooldownOnSpellCast_Spell
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_ChanceToResetCooldownOnSpellCast_Spell
	System.Void .ctor()

		base..ctor()
		return


