Type: Script_Buff_GrabToOwner


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single offset = this.Offset
		ulong local5 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		if (constant1 == 0)
		endif
        

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner
	System.Void .ctor()

		base..ctor()
		return


