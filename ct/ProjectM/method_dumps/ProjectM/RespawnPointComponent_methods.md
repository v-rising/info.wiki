Type: RespawnPointComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField spawnAnimationSequence = this.SpawnAnimationSequence
		ulong local5 = 0

		UnityEngine.GameObject gameObject = base.gameObject

		ProjectM.PrefabGuidComponent component = gameObject.GetComponent<ProjectM.PrefabGuidComponent>()

		spawnAnimationSequence.Convert(component, conversionSystem, local5) //(Object creator, GameObjectConversionSystem conversionSystem, SequenceGUID& sequenceGUID)
		ProjectM.PrefabGuidComponent spawnTravelBuffPrefab = this.SpawnTravelBuffPrefab

		System.Int32 guidHash = spawnTravelBuffPrefab.GuidHash
		ProjectM.PrefabGuidComponent spawnSleepingBuff = this.SpawnSleepingBuff
		System.Single single = this.SpawnExitOffset.z
		ProjectM.RespawnPointType respawnPointType = this.RespawnPointType
		ulong local16 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(spawnSleepingBuff, local16) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent spawnSleepingBuff2 = this.SpawnSleepingBuff

		    System.Int32 guidHash2 = spawnSleepingBuff2.GuidHash
		else
		    ulong local21 = 0

		    [instruction error - managed method being called is null]
		endif
        

		System.Boolean boolean2 = .AddComponentData<ProjectM.RespawnPoint>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.RespawnPoint>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointComponent
	System.Void .ctor()

		base..ctor()
		return


