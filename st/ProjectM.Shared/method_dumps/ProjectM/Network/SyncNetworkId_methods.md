Type: SyncNetworkId


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkId
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'NetworkId' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkId
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("NetworkSync.WriteNetworkId(ref netBuffer, ", snapshotFieldName, ");") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkId
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, " = NetworkSync.ReadNetworkId(ref netBuffer);") //(String str0, String str1)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkId
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_181C71176
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_181C71045
        endif

		if (".Equals(" == 0)
            goto INSN_181C71196
        endif

		INSN_181C71045:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_181C7107B
        endif

		if (".Equals(" == 0)
            goto INSN_181C711B6
        endif

		INSN_181C7107B:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_181C710BF
        endif

		if (", " == 0)
            goto INSN_181C711D6
        endif

		INSN_181C710BF:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_181C710F5
        endif

		if (", " == 0)
            goto INSN_181C711F6
        endif

		INSN_181C710F5:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_181C71139
        endif

		if (")" == 0)
            goto INSN_181C71216
        endif

		INSN_181C71139:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_181C71176:

		INSN_181C71196:

		INSN_181C711B6:

		INSN_181C711D6:

		INSN_181C711F6:

		INSN_181C71216:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncNetworkId
	static System.Boolean Equals(ProjectM.Network.NetworkId& var1, ProjectM.Network.NetworkId& var2)

		if (constant2 != constant1)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Byte generation = var2.Generation
		System.Boolean local4 = var1.Generation == generation
		return local4


