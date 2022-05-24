Type: Script_BloodBuff_Rogue_MountDamageBonus


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Rogue_MountDamageBonus
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single requiredBloodPercentage = this.RequiredBloodPercentage

		System.Boolean boolean = .AddComponentData<ProjectM.BloodBuffScript_Rogue_MountDamageBonus>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Rogue_MountDamageBonus
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_Rogue_MountDamageBonus
	System.Void .ctor()

		base..ctor()
		return


