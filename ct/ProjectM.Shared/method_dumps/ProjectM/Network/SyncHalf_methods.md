Type: SyncHalf


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncHalf
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'half' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncHalf
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("NetworkSync.WriteHalf(ref netBuffer, ", snapshotFieldName, ");") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncHalf
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, " = NetworkSync.ReadHalf(ref netBuffer);") //(String str0, String str1)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()


