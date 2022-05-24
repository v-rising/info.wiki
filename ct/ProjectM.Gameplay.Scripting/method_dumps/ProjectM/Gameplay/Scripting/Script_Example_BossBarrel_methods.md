Type: Script_Example_BossBarrel


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_BossBarrel
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Example_BossBarrel_DataShared>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_BossBarrel
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_BossBarrel
	System.Void .ctor()

		base..ctor()
		return


