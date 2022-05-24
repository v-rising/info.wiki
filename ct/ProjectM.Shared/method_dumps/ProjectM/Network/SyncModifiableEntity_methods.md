Type: SyncModifiableEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiableEntity
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ModifiableNetworkedEntity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiableEntity
	System.Type GetSnapshotFieldType(System.Reflection.FieldInfo targetField)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'NetworkId' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		return typeFromHandle



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiableEntity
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

	Declaring Type: ProjectM.Network.SyncModifiableEntity
	System.Void GenerateBeforeBufferDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String[] local3 = new System.String[5]

		if ("data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds." != 0)

		    if ("data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds." == 0)
                goto INSN_1836F98DE
            endif
		endif
        
		local3[0] = "data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds."
		System.String weakRefFieldId = context.WeakRefFieldId

		if (weakRefFieldId == 0)
            goto INSN_1836F97CC
        endif

		if ("data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds." == 0)
            goto INSN_1836F98FE
        endif

		INSN_1836F97CC:
		local3[1] = weakRefFieldId

		if (", " == 0)
            goto INSN_1836F9810
        endif

		if (", " == 0)
            goto INSN_1836F991E
        endif

		INSN_1836F9810:
		local3[2] = ", "
		System.String bufferLengthField = context.BufferLengthField

		if (bufferLengthField == 0)
            goto INSN_1836F984A
        endif

		if (", " == 0)
            goto INSN_1836F993E
        endif

		INSN_1836F984A:
		local3[3] = bufferLengthField

		if (");" == 0)
            goto INSN_1836F988E
        endif

		if (");" == 0)
            goto INSN_1836F995E
        endif

		INSN_1836F988E:
		local3[4] = ");"

		System.String string = System.String.Concat(local3) //(String[] values)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_1836F98DE:

		INSN_1836F98FE:

		INSN_1836F991E:

		INSN_1836F993E:

		INSN_1836F995E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiableEntity
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, " = NetworkSync.ReadNetworkId(ref netBuffer);") //(String str0, String str1)

		segment.Row(string) //(String row)

		if (context.IsBuffer == False)
		    System.String[] local7 = new System.String[5]

		    if ("data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, " != 0)

		        if ("data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, " == 0)
                    goto INSN_1836F9EA2
                endif
		    endif
            
		    local7[0] = "data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, "
		    System.String snapshotFieldName2 = context.SnapshotFieldName

		    if (snapshotFieldName2 == 0)
                goto INSN_1836F9C44
            endif

		    if ("data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, " == 0)
                goto INSN_1836F9EC2
            endif

		    INSN_1836F9C44:
		    local7[1] = snapshotFieldName2

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836F9C88
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836F9EE2
            endif

		    INSN_1836F9C88:
		    local7[2] = ", WeakRefFieldIds."
		    System.String weakRefFieldId = context.WeakRefFieldId

		    if (weakRefFieldId == 0)
                goto INSN_1836F9CC2
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836F9F02
            endif

		    INSN_1836F9CC2:
		    local7[3] = weakRefFieldId

		    if (");" == 0)
                goto INSN_1836F9D06
            endif

		    if (");" == 0)
                goto INSN_1836F9F22
            endif

		    INSN_1836F9D06:
		else
		    System.String[] local10 = new System.String[5]

		    if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " != 0)

		        if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " == 0)
                    goto INSN_1836F9F42
                endif
		    endif
            
		    local10[0] = "data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, "
		    System.String snapshotFieldName3 = context.SnapshotFieldName

		    if (snapshotFieldName3 == 0)
                goto INSN_1836F9D8B
            endif

		    if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " == 0)
                goto INSN_1836F9F62
            endif

		    INSN_1836F9D8B:
		    local10[1] = snapshotFieldName3

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836F9DCF
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836F9F82
            endif

		    INSN_1836F9DCF:
		    local10[2] = ", WeakRefFieldIds."
		    System.String weakRefFieldId2 = context.WeakRefFieldId

		    if (weakRefFieldId2 == 0)
                goto INSN_1836F9E09
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_1836F9FA2
            endif

		    INSN_1836F9E09:
		    local10[3] = weakRefFieldId2

		    if (", i);" == 0)
                goto INSN_1836F9E4D
            endif

		    if (", i);" == 0)
                goto INSN_1836F9FC2
            endif

		    INSN_1836F9E4D:
		endif
        
		local10[4] = ", i);"

		System.String string2 = System.String.Concat(local10) //(String[] values)

		segment.Row(string2) //(String row)

		segment.NewLine()
		return
		throw new System.NullReferenceException()

		INSN_1836F9EA2:

		INSN_1836F9EC2:

		INSN_1836F9EE2:

		INSN_1836F9F02:

		INSN_1836F9F22:

		INSN_1836F9F42:

		INSN_1836F9F62:

		INSN_1836F9F82:

		INSN_1836F9FA2:

		INSN_1836F9FC2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiableEntity
	System.Void GenerateCopyToSnapshotCode(ProjectM.CodeGeneration.CodeSegment segment, System.String snapshotFieldName, System.String fullRealFieldName)

		System.String string = System.String.Concat(snapshotFieldName, " = default;") //(String str0, String str1)

		segment.Row(string) //(String row)

		System.String string2 = System.String.Concat("if (GetNetworkId.HasComponent(", fullRealFieldName, ".Value.GetEntityOnServer()))") //(String str0, String str1, String str2)
		ulong local10 = 0

		ProjectM.CodeGeneration.CodeBlock codeBlock = segment.SubBlock(string2, local10) //(String header, BlockType blockType)

		System.String string3 = System.String.Concat(snapshotFieldName, " = GetNetworkId[", fullRealFieldName, ".Value.GetEntityOnServer()];") //(String str0, String str1, String str2, String str3)

		codeBlock.Row(string3) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncModifiableEntity
	System.Void GenerateCopyFromSnapshotCode(ProjectM.CodeGeneration.CodeSegment segment, System.String snapshotFieldName, System.String fullRealFieldName)

		System.String string = System.String.Concat(fullRealFieldName, " = ModifiableNetworkedEntity.ForceSet(", snapshotFieldName, ".GetNetworkedEntity(NetworkedIdToEntityMap));") //(String str0, String str1, String str2, String str3)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()


