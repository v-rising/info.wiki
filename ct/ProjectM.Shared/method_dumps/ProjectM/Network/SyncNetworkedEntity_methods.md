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
                goto INSN_1836FAD5E
            endif
		endif
        
		local3[0] = "data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds."
		System.String weakRefFieldId = context.WeakRefFieldId

		if (weakRefFieldId == 0)
            goto INSN_1836FAC4C
        endif

		if ("data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds." == 0)
            goto INSN_1836FAD7E
        endif

		INSN_1836FAC4C:
		local3[1] = weakRefFieldId

		if (", " == 0)
            goto INSN_1836FAC90
        endif

		if (", " == 0)
            goto INSN_1836FAD9E
        endif

		INSN_1836FAC90:
		local3[2] = ", "
		System.String bufferLengthField = context.BufferLengthField

		if (bufferLengthField == 0)
            goto INSN_1836FACCA
        endif

		if (", " == 0)
            goto INSN_1836FADBE
        endif

		INSN_1836FACCA:
		local3[3] = bufferLengthField

		if (");" == 0)
            goto INSN_1836FAD0E
        endif

		if (");" == 0)
            goto INSN_1836FADDE
        endif

		INSN_1836FAD0E:
		local3[4] = ");"

		System.String string = System.String.Concat(local3) //(String[] values)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_1836FAD5E:

		INSN_1836FAD7E:

		INSN_1836FAD9E:

		INSN_1836FADBE:

		INSN_1836FADDE:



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
                    goto INSN_1836FB322
                endif
		    endif
            
		    local7[0] = "data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, "
		    System.String snapshotFieldName2 = context.SnapshotFieldName

		    if (snapshotFieldName2 == 0)
                goto INSN_1836FB0C4
            endif

		    if ("data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, " == 0)
                goto INSN_1836FB342
            endif

		    INSN_1836FB0C4:
		    local7[1] = snapshotFieldName2

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836FB108
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836FB362
            endif

		    INSN_1836FB108:
		    local7[2] = ", WeakRefFieldIds."
		    System.String weakRefFieldId = context.WeakRefFieldId

		    if (weakRefFieldId == 0)
                goto INSN_1836FB142
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836FB382
            endif

		    INSN_1836FB142:
		    local7[3] = weakRefFieldId

		    if (");" == 0)
                goto INSN_1836FB186
            endif

		    if (");" == 0)
                goto INSN_1836FB3A2
            endif

		    INSN_1836FB186:
		else
		    System.String[] local10 = new System.String[5]

		    if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " != 0)

		        if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " == 0)
                    goto INSN_1836FB3C2
                endif
		    endif
            
		    local10[0] = "data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, "
		    System.String snapshotFieldName3 = context.SnapshotFieldName

		    if (snapshotFieldName3 == 0)
                goto INSN_1836FB20B
            endif

		    if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " == 0)
                goto INSN_1836FB3E2
            endif

		    INSN_1836FB20B:
		    local10[1] = snapshotFieldName3

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836FB24F
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836FB402
            endif

		    INSN_1836FB24F:
		    local10[2] = ", WeakRefFieldIds."
		    System.String weakRefFieldId2 = context.WeakRefFieldId

		    if (weakRefFieldId2 == 0)
                goto INSN_1836FB289
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836FB422
            endif

		    INSN_1836FB289:
		    local10[3] = weakRefFieldId2

		    if (", i);" == 0)
                goto INSN_1836FB2CD
            endif

		    if (", i);" == 0)
                goto INSN_1836FB442
            endif

		    INSN_1836FB2CD:
		endif
        
		local10[4] = ", i);"

		System.String string2 = System.String.Concat(local10) //(String[] values)

		segment.Row(string2) //(String row)

		segment.NewLine()
		return
		throw new System.NullReferenceException()

		INSN_1836FB322:

		INSN_1836FB342:

		INSN_1836FB362:

		INSN_1836FB382:

		INSN_1836FB3A2:

		INSN_1836FB3C2:

		INSN_1836FB3E2:

		INSN_1836FB402:

		INSN_1836FB422:

		INSN_1836FB442:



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


