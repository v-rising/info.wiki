Type: Script_Spectral_Empower


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Spectral_Empower
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.KnockbackPowerAsset knockbackPowerAsset = this.KnockbackPowerAsset
		ulong local5 = 0

		ProjectM.KnockbackPower knockbackPower = .Convert()
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		  = knockbackPower.
		System.Single knockbackDuration = this.KnockbackDuration
		System.Single knockbackRange = this.KnockbackRange
		System.Single damageBonus = this.DamageBonus

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Spectral_Empower_DataServer>()
		ProjectM.Sequencer.SequenceField empowerSequence = this.EmpowerSequence

		ProjectM.SequenceGUID sequenceGUID = empowerSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local16 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Spectral_Empower_DataClient>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Spectral_Empower
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Spectral_Empower
	System.Void .ctor()

		base..ctor()
		return


