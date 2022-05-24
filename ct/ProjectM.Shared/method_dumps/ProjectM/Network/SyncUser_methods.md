Type: SyncUser


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncUser
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'User' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncUser
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("netBuffer.Write((int)", snapshotFieldName, ".Index);") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat("netBuffer.Write((int)", snapshotFieldName2, ".Generation);") //(String str0, String str1, String str2)

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncUser
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, ".Index = netBuffer.ReadInt32();") //(String str0, String str1)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat(snapshotFieldName2, ".Generation = netBuffer.ReadInt32();") //(String str0, String str1)

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncUser
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_1836FE8A6
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_1836FE775
        endif

		if (".Equals(" == 0)
            goto INSN_1836FE8C6
        endif

		INSN_1836FE775:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_1836FE7AB
        endif

		if (".Equals(" == 0)
            goto INSN_1836FE8E6
        endif

		INSN_1836FE7AB:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_1836FE7EF
        endif

		if (", " == 0)
            goto INSN_1836FE906
        endif

		INSN_1836FE7EF:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_1836FE825
        endif

		if (", " == 0)
            goto INSN_1836FE926
        endif

		INSN_1836FE825:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_1836FE869
        endif

		if (")" == 0)
            goto INSN_1836FE946
        endif

		INSN_1836FE869:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_1836FE8A6:

		INSN_1836FE8C6:

		INSN_1836FE8E6:

		INSN_1836FE906:

		INSN_1836FE926:

		INSN_1836FE946:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncUser
	static System.Boolean Equals(ProjectM.Network.User& var1, ProjectM.Network.User& var2)

		if (constant2 != constant1)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Int32 generation = var2.Generation
		System.Boolean local4 = var1.Generation == generation
		return local4


