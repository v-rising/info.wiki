Type: Script_BloodBuff_Scholar_MovementSpeedOnCast


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Scholar_MovementSpeedOnCast
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent movementBuff = this.MovementBuff
		System.Single chanceToGainMovementOnCast_Min = this.ChanceToGainMovementOnCast_Min
		System.Single chanceToGainMovementOnCast_Max = this.ChanceToGainMovementOnCast_Max
		StunLocalization.LocalizationKey localizationKey = this.SCT

		System.Int32 guidHash = movementBuff.GuidHash
		chanceToGainMovementOnCast_Min = local10

		System.Boolean boolean = .AddComponentData<ProjectM.BloodBuffScript_Scholar_MovementSpeedOnCast>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Scholar_MovementSpeedOnCast
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Scholar_MovementSpeedOnCast
	System.Void .ctor()

		base..ctor()
		return


