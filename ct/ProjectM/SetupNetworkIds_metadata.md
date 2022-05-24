Type: ProjectM.Network.SetupNetworkIds:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IJobChunk

	Field: NetworkIdToEntityMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FreeIds
		Type: Unity.Collections.NativeQueue`1<System.Int32>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: IdGenerations
		Type: Unity.Collections.NativeList`1<System.Byte>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: EntityTypeHandle
		Type: Unity.Entities.EntityTypeHandle
		Offset in Defining Type: 0x38
		Has Default: False

	Field: NetworkIdTypeHandle
		Type: Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: GrowIdGenerations:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02135A40
		Ram Offset 0x182136c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idGenerations
			Type: Unity.Collections.NativeList`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: freeIds
			Type: Unity.Collections.NativeQueue`1<System.Int32>
			Default Value: 
		Parameter 2:
			Name: maxNetworkIndex
			Type: System.Int32
			Default Value: 
	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021355D0
		Ram Offset 0x1821367d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: chunk
			Type: Unity.Entities.ArchetypeChunk
			Default Value: 
		Parameter 1:
			Name: chunkIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: firstEntityIndex
			Type: System.Int32
			Default Value: 