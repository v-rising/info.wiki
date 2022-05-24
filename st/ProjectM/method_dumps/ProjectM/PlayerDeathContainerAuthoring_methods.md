Type: PlayerDeathContainerAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerDeathContainerAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.PlayerDeathContainer>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerDeathContainerAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		ProjectM.UserOwnerComponent component = base.GetComponent<ProjectM.UserOwnerComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean != False)

		    syncedCollection.Include<ProjectM.UserOwner>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerDeathContainerAuthoring
	System.Void .ctor()

		base..ctor()
		return


