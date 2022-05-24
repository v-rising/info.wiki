Type: Script_Summon_Castle_Location


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle_Location
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Summon_Castle_Location_Tag>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle_Location
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle_Location
	System.Void .ctor()

		base..ctor()
		return


