Type: Script_Inspect_Target


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Script_Inspect_Target
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		StunLocalization.LocalizationKey loreText = this.LoreText

		System.Guid guid = .ToGuid()

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Script_InspectTarget_Data>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Script_Inspect_Target
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Gameplay.Script_InspectTarget_Data>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Script_Inspect_Target
	System.Void .ctor()

		base..ctor()
		return


