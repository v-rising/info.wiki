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
                goto INSN_181C7005E
            endif
		endif
        
		local3[0] = "data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds."
		System.String weakRefFieldId = context.WeakRefFieldId

		if (weakRefFieldId == 0)
            goto INSN_181C6FF4C
        endif

		if ("data.WeakRefTracker.SetBufferLength(data.NetworkId, WeakRefFieldIds." == 0)
            goto INSN_181C7007E
        endif

		INSN_181C6FF4C:
		local3[1] = weakRefFieldId

		if (", " == 0)
            goto INSN_181C6FF90
        endif

		if (", " == 0)
            goto INSN_181C7009E
        endif

		INSN_181C6FF90:
		local3[2] = ", "
		System.String bufferLengthField = context.BufferLengthField

		if (bufferLengthField == 0)
            goto INSN_181C6FFCA
        endif

		if (", " == 0)
            goto INSN_181C700BE
        endif

		INSN_181C6FFCA:
		local3[3] = bufferLengthField

		if (");" == 0)
            goto INSN_181C7000E
        endif

		if (");" == 0)
            goto INSN_181C700DE
        endif

		INSN_181C7000E:
		local3[4] = ");"

		System.String string = System.String.Concat(local3) //(String[] values)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_181C7005E:

		INSN_181C7007E:

		INSN_181C7009E:

		INSN_181C700BE:

		INSN_181C700DE:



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
                    goto INSN_181C70622
                endif
		    endif
            
		    local7[0] = "data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, "
		    System.String snapshotFieldName2 = context.SnapshotFieldName

		    if (snapshotFieldName2 == 0)
                goto INSN_181C703C4
            endif

		    if ("data.WeakRefTracker.AddOrUpdateComponentWeakRef(data.NetworkId, " == 0)
                goto INSN_181C70642
            endif

		    INSN_181C703C4:
		    local7[1] = snapshotFieldName2

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C70408
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C70662
            endif

		    INSN_181C70408:
		    local7[2] = ", WeakRefFieldIds."
		    System.String weakRefFieldId = context.WeakRefFieldId

		    if (weakRefFieldId == 0)
                goto INSN_181C70442
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C70682
            endif

		    INSN_181C70442:
		    local7[3] = weakRefFieldId

		    if (");" == 0)
                goto INSN_181C70486
            endif

		    if (");" == 0)
                goto INSN_181C706A2
            endif

		    INSN_181C70486:
		else
		    System.String[] local10 = new System.String[5]

		    if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " != 0)

		        if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " == 0)
                    goto INSN_181C706C2
                endif
		    endif
            
		    local10[0] = "data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, "
		    System.String snapshotFieldName3 = context.SnapshotFieldName

		    if (snapshotFieldName3 == 0)
                goto INSN_181C7050B
            endif

		    if ("data.WeakRefTracker.AddOrUpdateBufferWeakRef(data.NetworkId, " == 0)
                goto INSN_181C706E2
            endif

		    INSN_181C7050B:
		    local10[1] = snapshotFieldName3

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C7054F
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C70702
            endif

		    INSN_181C7054F:
		    local10[2] = ", WeakRefFieldIds."
		    System.String weakRefFieldId2 = context.WeakRefFieldId

		    if (weakRefFieldId2 == 0)
                goto INSN_181C70589
            endif

		    if (", WeakRefFieldIds." == 0)
                goto INSN_181C70722
            endif

		    INSN_181C70589:
		    local10[3] = weakRefFieldId2

		    if (", i);" == 0)
                goto INSN_181C705CD
            endif

		    if (", i);" == 0)
                goto INSN_181C70742
            endif

		    INSN_181C705CD:
		endif
        
		local10[4] = ", i);"

		System.String string2 = System.String.Concat(local10) //(String[] values)

		segment.Row(string2) //(String row)

		segment.NewLine()
		return
		throw new System.NullReferenceException()

		INSN_181C70622:

		INSN_181C70642:

		INSN_181C70662:

		INSN_181C70682:

		INSN_181C706A2:

		INSN_181C706C2:

		INSN_181C706E2:

		INSN_181C70702:

		INSN_181C70722:

		INSN_181C70742:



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


