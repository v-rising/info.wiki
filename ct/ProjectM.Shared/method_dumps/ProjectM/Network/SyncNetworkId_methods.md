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
                goto INSN_1836FA9F6
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_1836FA8C5
        endif

		if (".Equals(" == 0)
            goto INSN_1836FAA16
        endif

		INSN_1836FA8C5:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_1836FA8FB
        endif

		if (".Equals(" == 0)
            goto INSN_1836FAA36
        endif

		INSN_1836FA8FB:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_1836FA93F
        endif

		if (", " == 0)
            goto INSN_1836FAA56
        endif

		INSN_1836FA93F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_1836FA975
        endif

		if (", " == 0)
            goto INSN_1836FAA76
        endif

		INSN_1836FA975:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_1836FA9B9
        endif

		if (")" == 0)
            goto INSN_1836FAA96
        endif

		INSN_1836FA9B9:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_1836FA9F6:

		INSN_1836FAA16:

		INSN_1836FAA36:

		INSN_1836FAA56:

		INSN_1836FAA76:

		INSN_1836FAA96:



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


