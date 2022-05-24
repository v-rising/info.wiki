Type: SyncTerrainChunk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncTerrainChunk
	System.Void .ctor(ProjectM.Network.OverflowHandling overflowHandling, System.String fieldPostfix, System.String customSnapshotFieldName)
		System.Int32 local4 = overflowHandling.value__

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TerrainChunk' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		this._OverflowHandling = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncTerrainChunk
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("(int)", snapshotFieldName, ".ChunkCoordinate.x") //(String str0, String str1, String str2)
		ProjectM.Network.OverflowHandling _OverflowHandling = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode(segment, "0", "TileConstants.MAX_WORLD_CHUNK_COUNT", string, _OverflowHandling) //(CodeSegment segment, String min, String max, String valuePath, OverflowHandling overflowHandling)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat("(int)", snapshotFieldName2, ".ChunkCoordinate.y") //(String str0, String str1, String str2)
		ProjectM.Network.OverflowHandling _OverflowHandling2 = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode(segment, "0", "TileConstants.MAX_WORLD_CHUNK_COUNT", string2, _OverflowHandling2) //(CodeSegment segment, String min, String max, String valuePath, OverflowHandling overflowHandling)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncTerrainChunk
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, ".ChunkCoordinate.x") //(String str0, String str1)
		ulong local6 = 0

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode(segment, "0", "TileConstants.MAX_WORLD_CHUNK_COUNT", string, local6) //(CodeSegment segment, String min, String max, String valuePath, String castToType)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat(snapshotFieldName2, ".ChunkCoordinate.y") //(String str0, String str1)

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode(segment, "0", "TileConstants.MAX_WORLD_CHUNK_COUNT", string2, local6) //(CodeSegment segment, String min, String max, String valuePath, String castToType)
		return


