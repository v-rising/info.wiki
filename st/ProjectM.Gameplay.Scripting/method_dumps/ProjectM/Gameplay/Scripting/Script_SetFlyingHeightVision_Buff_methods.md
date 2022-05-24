Type: Script_SetFlyingHeightVision_Buff


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared>(entity, local5) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		if (constant1 == 0)
		endif
        

		syncedCollection.Include<ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff
	System.Void .ctor()

		base..ctor()
		return


