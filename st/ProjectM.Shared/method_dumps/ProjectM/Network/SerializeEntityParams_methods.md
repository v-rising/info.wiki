Type: SerializeEntityParams


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeEntityParams
	System.Void .ctor(ProjectM.Terrain.TerrainChunk userChunk, Unity.Entities.Entity entity, ProjectM.Network.NetworkSnapshot snapshotType, System.Int32 lastAckedServerFrame, ProjectM.Network.NetProfilerData/ParallelJobWriter netProfiler, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.EntitySyncType> entitiesNetworked, ProjectM.PrefabGUID prefabGuid)
		this.LastAckedServerFrame = 0
		this.NetProfiler = 0
		this.UserChunk = userChunk
		this.Entity = entity
		this.NetworkSnapshot = snapshotType
		this.PrefabGUID = 0
		this.EntitiesNetworked = 
		return


