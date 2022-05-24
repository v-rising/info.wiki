Type: SyncGuid


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncGuid
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Guid' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncGuid
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("SyncGuid.SerializeGuid(", snapshotFieldName, ", ref netBuffer);") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncGuid
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, " = SyncGuid.DeserializeGuid(ref netBuffer);") //(String str0, String str1)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncGuid
	static System.Void SerializeGuid(System.Guid& guid, Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0

		System.Byte item = .Item

		netBuffer.Write(item) //(Byte source)
		local2 += 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncGuid
	static System.Guid DeserializeGuid(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = il2cppMethodInfo.ReadByte()

		System.Byte byte2 = il2cppMethodInfo.ReadByte()

		System.Byte byte3 = il2cppMethodInfo.ReadByte()

		System.Byte byte4 = il2cppMethodInfo.ReadByte()

		System.Byte byte5 = il2cppMethodInfo.ReadByte()

		System.Byte byte6 = il2cppMethodInfo.ReadByte()

		System.Byte byte7 = il2cppMethodInfo.ReadByte()

		System.Byte byte8 = il2cppMethodInfo.ReadByte()

		System.Byte byte9 = il2cppMethodInfo.ReadByte()

		System.Byte byte10 = il2cppMethodInfo.ReadByte()

		System.Byte byte11 = il2cppMethodInfo.ReadByte()

		System.Byte byte12 = il2cppMethodInfo.ReadByte()

		System.Byte byte13 = il2cppMethodInfo.ReadByte()

		System.Byte byte14 = il2cppMethodInfo.ReadByte()

		System.Byte byte15 = il2cppMethodInfo.ReadByte()

		System.Byte byte16 = .ReadByte()
		ulong local33 = 0

		[instruction error - managed method being called is null]
		return constant3


