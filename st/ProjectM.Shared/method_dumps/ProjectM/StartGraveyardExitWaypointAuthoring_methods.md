Type: StartGraveyardExitWaypointAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.StartGraveyardExitWaypointAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.TeleportBuffAuthoring> customTeleportBuff = this.CustomTeleportBuff

		System.Boolean isReferenceSet = customTeleportBuff.IsReferenceSet

		if (isReferenceSet != False)
		    ProjectM.WeakAssetReference`1<ProjectM.TeleportBuffAuthoring> customTeleportBuff2 = this.CustomTeleportBuff

		    ProjectM.PrefabGUID prefabGUID = customTeleportBuff2.GetPrefabGUID()
		else
		    ulong local10 = 0
		endif
        

		System.Boolean boolean = .AddComponentData<ProjectM.StartGraveyardExitWaypoint>(entity, local10) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StartGraveyardExitWaypointAuthoring
	System.Void .ctor()

		base..ctor()
		return


