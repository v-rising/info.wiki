Type: SyncModifiableBool


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiableBool
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ModifiableBool' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiableBool
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("netBuffer.Write((bool)", snapshotFieldName, ".Value);") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiableBool
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, " = ModifiableBool.ForceSet(netBuffer.ReadBoolean());") //(String str0, String str1)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()


