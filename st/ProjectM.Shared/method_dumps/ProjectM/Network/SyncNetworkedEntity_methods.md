Type: SyncNetworkedEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkedEntity
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'NetworkedEntity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkedEntity
	System.Type GetSnapshotFieldType(System.Reflection.FieldInfo targetField)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'NetworkId' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		return typeFromHandle



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkedEntity
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("NetworkSync.WriteNetworkId(ref netBuffer, ", snapshotFieldName, ");") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat("data.EntitiesNetworked.TryAdd(", snapshotFieldName2, ", EntitySyncType.Weak);") //(String str0, String str1, String str2)

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkedEntity
	System.Void GenerateBeforeBufferDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String[] local3 = new System.String[5]

		if ("data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds." != 0)

		    if ("data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds." == 0)
                goto INSN_181C714DE
            endif
		endif
        
		local3[0] = "data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds."
		System.String weakRefFieldId = context.WeakRefFieldId

		if (weakRefFieldId == 0)
            goto INSN_181C713CC
        endif

		if ("data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds." == 0)
            goto INSN_181C714FE
        endif

		INSN_181C713CC:
		local3[1] = weakRefFieldId

		if (", " == 0)
            goto INSN_181C71410
        endif

		if (", " == 0)
            goto INSN_181C7151E
        endif

		INSN_181C71410:
		local3[2] = ", "
		System.String bufferLengthField = context.BufferLengthField

		if (bufferLengthField == 0)
            goto INSN_181C7144A
        endif

		if (", " == 0)
            goto INSN_181C7153E
        endif

		INSN_181C7144A:
		local3[3] = bufferLengthField

		if (");" == 0)
            goto INSN_181C7148E
        endif

		if (");" == 0)
            goto INSN_181C7155E
        endif

		INSN_181C7148E:
		local3[4] = ");"

		System.String string = System.String.Concat(local3) //(String[] values)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_181C714DE:

		INSN_181C714FE:

		INSN_181C7151E:

		INSN_181C7153E:

		INSN_181C7155E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkedEntity
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, " = NetworkSync.ReadNetworkId(ref netBuffer);") //(String str0, String str1)

		segment.Row(string) //(String row)

		if (context.IsBuffer == False)
		    System.String[] local7 = new System.String[5]

		    if ("data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, " != 0)

		        if ("data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, " == 0)
                    goto INSN_181C71AA2
                endif
		    endif
            
		    local7[0] = "data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, "
		    System.String snapshotFieldName2 = context.SnapshotFieldName

		    if (snapshotFieldName2 == 0)
                goto INSN_181C71844
            endif

		    if ("data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, " == 0)
                goto INSN_181C71AC2
            endif

		    INSN_181C71844:
		    local7[1] = snapshotFieldName2

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C71888
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C71AE2
            endif

		    INSN_181C71888:
		    local7[2] = ", WeakRefFieldIds."
		    System.String weakRefFieldId = context.WeakRefFieldId

		    if (weakRefFieldId == 0)
                goto INSN_181C718C2
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C71B02
            endif

		    INSN_181C718C2:
		    local7[3] = weakRefFieldId

		    if (");" == 0)
                goto INSN_181C71906
            endif

		    if (");" == 0)
                goto INSN_181C71B22
            endif

		    INSN_181C71906:
		else
		    System.String[] local10 = new System.String[5]

		    if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " != 0)

		        if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " == 0)
                    goto INSN_181C71B42
                endif
		    endif
            
		    local10[0] = "data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, "
		    System.String snapshotFieldName3 = context.SnapshotFieldName

		    if (snapshotFieldName3 == 0)
                goto INSN_181C7198B
            endif

		    if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " == 0)
                goto INSN_181C71B62
            endif

		    INSN_181C7198B:
		    local10[1] = snapshotFieldName3

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C719CF
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C71B82
            endif

		    INSN_181C719CF:
		    local10[2] = ", WeakRefFieldIds."
		    System.String weakRefFieldId2 = context.WeakRefFieldId

		    if (weakRefFieldId2 == 0)
                goto INSN_181C71A09
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C71BA2
            endif

		    INSN_181C71A09:
		    local10[3] = weakRefFieldId2

		    if (", i);" == 0)
                goto INSN_181C71A4D
            endif

		    if (", i);" == 0)
                goto INSN_181C71BC2
            endif

		    INSN_181C71A4D:
		endif
        
		local10[4] = ", i);"

		System.String string2 = System.String.Concat(local10) //(String[] values)

		segment.Row(string2) //(String row)

		segment.NewLine()
		return
		throw new System.NullReferenceException()

		INSN_181C71AA2:

		INSN_181C71AC2:

		INSN_181C71AE2:

		INSN_181C71B02:

		INSN_181C71B22:

		INSN_181C71B42:

		INSN_181C71B62:

		INSN_181C71B82:

		INSN_181C71BA2:

		INSN_181C71BC2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkedEntity
	System.Void GenerateCopyToSnapshotCode(ProjectM.CodeGeneration.CodeSegment segment, System.String snapshotFieldName, System.String fullRealFieldName)

		System.String string = System.String.Concat(snapshotFieldName, " = default;") //(String str0, String str1)

		segment.Row(string) //(String row)

		System.String string2 = System.String.Concat("if (GetNetworkId.HasComponent(", fullRealFieldName, ".GetEntityOnServer()))") //(String str0, String str1, String str2)
		ulong local10 = 0

		ProjectM.CodeGeneration.CodeBlock codeBlock = segment.SubBlock(string2, local10) //(String header, BlockType blockType)

		System.String string3 = System.String.Concat(snapshotFieldName, " = GetNetworkId[", fullRealFieldName, ".GetEntityOnServer()];") //(String str0, String str1, String str2, String str3)

		codeBlock.Row(string3) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkedEntity
	System.Void GenerateCopyFromSnapshotCode(ProjectM.CodeGeneration.CodeSegment segment, System.String snapshotFieldName, System.String fullRealFieldName)

		System.String string = System.String.Concat(fullRealFieldName, " = ", snapshotFieldName, ".GetNetworkedEntity(NetworkedIdToEntityMap);") //(String str0, String str1, String str2, String str3)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()


