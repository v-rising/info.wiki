Type: Script_LifeLeech


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LifeLeech
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.Create()

		System.Boolean boolean = .AddComponentData<ProjectM.LifeLeech>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LifeLeech
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.LifeLeech>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LifeLeech
	System.Void .ctor()

		base..ctor()
		return


