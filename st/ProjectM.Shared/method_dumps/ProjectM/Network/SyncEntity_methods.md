Type: SyncEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEntity
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Entity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEntity
	System.Type GetSnapshotFieldType(System.Reflection.FieldInfo targetField)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'NetworkId' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		return typeFromHandle



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEntity
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("NetworkSync.WriteNetworkId(ref netBuffer, ", snapshotFieldName, ");") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat("data.EntitiesNetworked[", snapshotFieldName2, "] = EntitySyncType.Hard;") //(String str0, String str1, String str2)

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEntity
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, " = NetworkSync.ReadNetworkId(ref netBuffer);") //(String str0, String str1)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEntity
	System.Void GenerateCopyFromSnapshotCode(ProjectM.CodeGeneration.CodeSegment segment, System.String snapshotFieldName, System.String fullRealFieldName)
		System.String[] local4 = new System.String[5]

		if ("NetworkedIdToEntityMap.TryGetValue(" != 0)

		    if ("NetworkedIdToEntityMap.TryGetValue(" == 0)
                goto INSN_181C6B0C9
            endif
		endif
        
		local4[0] = "NetworkedIdToEntityMap.TryGetValue("

		if (snapshotFieldName == 0)
            goto INSN_181C6AFBB
        endif

		if ("NetworkedIdToEntityMap.TryGetValue(" == 0)
            goto INSN_181C6B0E9
        endif

		INSN_181C6AFBB:
		local4[1] = snapshotFieldName

		if (", out " == 0)
            goto INSN_181C6AFFF
        endif

		if (", out " == 0)
            goto INSN_181C6B109
        endif

		INSN_181C6AFFF:
		local4[2] = ", out "

		if (fullRealFieldName == 0)
            goto INSN_181C6B035
        endif

		if (", out " == 0)
            goto INSN_181C6B129
        endif

		INSN_181C6B035:
		local4[3] = fullRealFieldName

		if (");" == 0)
            goto INSN_181C6B079
        endif

		if (");" == 0)
            goto INSN_181C6B149
        endif

		INSN_181C6B079:
		local4[4] = ");"

		System.String string = System.String.Concat(local4) //(String[] values)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_181C6B0C9:

		INSN_181C6B0E9:

		INSN_181C6B109:

		INSN_181C6B129:

		INSN_181C6B149:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEntity
	System.Void GenerateCopyToSnapshotCode(ProjectM.CodeGeneration.CodeSegment segment, System.String snapshotFieldName, System.String fullRealFieldName)

		System.String string = System.String.Concat(snapshotFieldName, " = default;") //(String str0, String str1)

		segment.Row(string) //(String row)

		System.String string2 = System.String.Concat("if (GetNetworkId.HasComponent(", fullRealFieldName, "))") //(String str0, String str1, String str2)
		ulong local10 = 0

		ProjectM.CodeGeneration.CodeBlock codeBlock = segment.SubBlock(string2, local10) //(String header, BlockType blockType)

		System.String string3 = System.String.Concat(snapshotFieldName, " = GetNetworkId[", fullRealFieldName, "];") //(String str0, String str1, String str2, String str3)

		codeBlock.Row(string3) //(String row)
		return
		throw new System.NullReferenceException()


