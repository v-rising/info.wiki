Type: ArchetypeChunkUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: DumpChunkFragmentation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB1660
		Ram Offset 0x180fb2260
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
		File Offset 0x00FB0770
		Ram Offset 0x180fb1370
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
		File Offset 0x00FB0E00
		Ram Offset 0x180fb1a00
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