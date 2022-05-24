Type: ProjectM.Network.SerializeEntityParams:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: UserChunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: NetworkSnapshot
		Type: ProjectM.Network.NetworkSnapshot
		Offset in Defining Type: 0x10
		Has Default: False

	Field: LastAckedServerFrame
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: PrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: NetProfiler
		Type: ProjectM.Network.NetProfilerData/ParallelJobWriter
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: EntitiesNetworked
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.EntitySyncType>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE0950
		Ram Offset 0x182ee1b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshot
			Default Value: 
		Parameter 3:
			Name: lastAckedServerFrame
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: netProfiler
			Type: ProjectM.Network.NetProfilerData/ParallelJobWriter
			Default Value: 
		Parameter 5:
			Name: entitiesNetworked
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, ProjectM.Network.EntitySyncType>
			Default Value: 
		Parameter 6:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 