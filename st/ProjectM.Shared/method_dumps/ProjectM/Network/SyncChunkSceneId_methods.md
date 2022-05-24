Type: SyncChunkSceneId


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncChunkSceneId
	System.Void .ctor(ProjectM.Network.OverflowHandling overflowHandling, System.String fieldPostfix, System.String customSnapshotFieldName)
		System.Int32 local4 = overflowHandling.value__

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ChunkSceneId' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		this._OverflowHandling = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncChunkSceneId
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("(int)", snapshotFieldName, ".Coordinate.ChunkCoordinate.x") //(String str0, String str1, String str2)
		ProjectM.Network.OverflowHandling _OverflowHandling = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode(segment, "0", "TileConstants.MAX_WORLD_CHUNK_COUNT", string, _OverflowHandling) //(CodeSegment segment, String min, String max, String valuePath, OverflowHandling overflowHandling)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat("(int)", snapshotFieldName2, ".Coordinate.ChunkCoordinate.y") //(String str0, String str1, String str2)
		ProjectM.Network.OverflowHandling _OverflowHandling2 = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode(segment, "0", "TileConstants.MAX_WORLD_CHUNK_COUNT", string2, _OverflowHandling2) //(CodeSegment segment, String min, String max, String valuePath, OverflowHandling overflowHandling)
		System.String snapshotFieldName3 = context.SnapshotFieldName

		System.String string3 = System.String.Concat(snapshotFieldName3, ".SceneType") //(String str0, String str1)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ChunkSceneType' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local18 = 0

		ProjectM.Network.SyncEnum.GenerateSerializeEnumCode(segment, string3, typeFromHandle, local18) //(CodeSegment segment, String enumFieldName, Type enumType, SyncEnumType syncEnumType)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncChunkSceneId
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, ".Coordinate.ChunkCoordinate.x") //(String str0, String str1)
		ulong local6 = 0

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode(segment, "0", "TileConstants.MAX_WORLD_CHUNK_COUNT", string, local6) //(CodeSegment segment, String min, String max, String valuePath, String castToType)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat(snapshotFieldName2, ".Coordinate.ChunkCoordinate.y") //(String str0, String str1)

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode(segment, "0", "TileConstants.MAX_WORLD_CHUNK_COUNT", string2, local6) //(CodeSegment segment, String min, String max, String valuePath, String castToType)
		System.String snapshotFieldName3 = context.SnapshotFieldName

		System.String string3 = System.String.Concat(snapshotFieldName3, ".SceneType") //(String str0, String str1)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ChunkSceneType' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local15 = 0

		ProjectM.Network.SyncEnum.GenerateDeserializeEnumCode(segment, string3, typeFromHandle, local15) //(CodeSegment segment, String enumFieldName, Type enumType, SyncEnumType syncEnumType)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncChunkSceneId
	System.Void SerializeAdditionalSettingsForComparison(System.Reflection.FieldInfo targetField, System.IO.BinaryWriter writer)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ChunkSceneType' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local6 = 0

		ProjectM.Network.SyncEnum.SerializeAdditionalSettingsForComparison(typeFromHandle, writer, local6) //(Type enumType, BinaryWriter writer, SyncEnumType syncEnumType)
		return


