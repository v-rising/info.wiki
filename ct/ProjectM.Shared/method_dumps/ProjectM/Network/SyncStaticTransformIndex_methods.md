Type: SyncStaticTransformIndex


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncStaticTransformIndex
	System.Void .ctor(System.Boolean writeRelativeToPlayer, System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'StaticTransformIndex' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		this._WriteRelativeToPlayer = writeRelativeToPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncStaticTransformIndex
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		ulong local4 = 0

		if (this._WriteRelativeToPlayer == local4)

		    System.String string = System.String.Concat("NetworkSync.WriteStaticTransformIndex(ref netBuffer, ", snapshotFieldName, ");") //(String str0, String str1, String str2)

		    segment.Row(string) //(String row)
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncStaticTransformIndex
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		ulong local4 = 0

		if (this._WriteRelativeToPlayer == local4)

		    System.String string = System.String.Concat(snapshotFieldName, " = NetworkSync.ReadStaticTransformIndex(ref netBuffer);") //(String str0, String str1)

		    segment.Row(string) //(String row)
		    return
		endif
        
		throw new System.NullReferenceException()


