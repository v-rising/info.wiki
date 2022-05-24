Type: Script_BloodBuff_FirstStrike


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_FirstStrike
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.BloodBuffScript_FirstStrike>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_FirstStrike
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_FirstStrike
	System.Void .ctor()

		base..ctor()
		return


