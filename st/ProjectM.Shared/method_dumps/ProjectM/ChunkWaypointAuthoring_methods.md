Type: ChunkWaypointAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkWaypointAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.TeleportBuffAuthoring> teleportBuff = this.TeleportBuff
		ulong local5 = 0
		System.Boolean defaultUnlocked = this.DefaultUnlocked

		System.Boolean isReferenceSet = teleportBuff.IsReferenceSet

		if (isReferenceSet != False)
		    ProjectM.WeakAssetReference`1<ProjectM.TeleportBuffAuthoring> teleportBuff2 = this.TeleportBuff

		    ProjectM.PrefabGUID prefabGUID = teleportBuff2.GetPrefabGUID()
		    System.Int32 local12 = prefabGUID.GuidHash
		endif
        

		System.Boolean boolean = .AddComponentData<ProjectM.ChunkWaypoint>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkWaypointAuthoring
	System.Void .ctor()

		base..ctor()
		return


