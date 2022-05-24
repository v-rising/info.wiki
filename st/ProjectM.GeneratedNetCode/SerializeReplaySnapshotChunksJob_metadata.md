Type: ProjectM.Replays.SerializeReplaySnapshotChunksJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Jobs.IJob

	Nested Types:
		ProjectM.Replays.SerializeReplaySnapshotChunksJob/ComponentInfo

	Field: Chunks
		Type: Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Entities
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PrefabGuids
		Type: Unity.Collections.NativeArray`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: NetworkIds
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: NetworkedComponentLookup
		Type: Unity.Collections.NativeHashMap`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: NetworkedComponentSet
		Type: Unity.Collections.NativeHashSet`1<System.Int32>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: NetworkedComponentSizes
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: GetNetworkIndexToNetworkIdMap
		Type: Unity.Collections.NativeHashMap`2<System.Int32,ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: NetBufferData
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: NetBufferLengthBitsResult
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x90
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BA2630
		Ram Offset 0x181ba3230
		Virtual Method Slot: 4
