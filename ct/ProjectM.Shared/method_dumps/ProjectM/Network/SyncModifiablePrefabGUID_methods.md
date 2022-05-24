Type: SyncModifiablePrefabGUID


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiablePrefabGUID
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ModifiablePrefabGUID' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiablePrefabGUID
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("netBuffer.Write((int)", snapshotFieldName, ".Value.GuidHash);") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiablePrefabGUID
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, " = ModifiablePrefabGUID.ForceSet(new PrefabGUID(netBuffer.ReadInt32()));") //(String str0, String str1)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()


