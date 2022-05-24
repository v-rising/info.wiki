Type: ArchetypeChunkUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: DumpChunkFragmentation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027ADEE0
		Ram Offset 0x1827af0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: extraDebugging
			Type: System.Boolean
			Default Value: 
	Method: AnalyzeChunkFragmentation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027ACFF0
		Ram Offset 0x1827ae1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: logResult
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: extraDebugging
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: totalArchetypes
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: totalWastedChunks
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: totalChunks
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: chunksWithShared
			Type: System.Int32
			Default Value: 
	Method: CalculateWastedChunksInArchetype:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027AD680
		Ram Offset 0x1827ae880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: chunksInArchetype
			Type: Unity.Collections.NativeList`1<Unity.Entities.ArchetypeChunk>
			Default Value: 
		Parameter 2:
			Name: sameChunks
			Type: Unity.Collections.NativeList`1<System.Int32>
			Default Value: 
		Parameter 3:
			Name: logResult
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: extraDebugging
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: wastedChunks
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: sharedChunks
			Type: System.Int32
			Default Value: 