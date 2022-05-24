Type: Script_BloodBuff_Brute_HealthRegenBonus


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Brute_HealthRegenBonus
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single requiredBloodPercentage = this.RequiredBloodPercentage

		System.Boolean boolean = .AddComponentData<ProjectM.BloodBuffScript_Brute_HealthRegenBonus>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Brute_HealthRegenBonus
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Brute_HealthRegenBonus
	System.Void .ctor()

		base..ctor()
		return


