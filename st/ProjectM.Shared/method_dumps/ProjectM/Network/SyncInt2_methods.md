Type: SyncInt2


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncInt2
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'int2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncInt2
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("netBuffer.Write((int)", snapshotFieldName, ".x);") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat("netBuffer.Write((int)", snapshotFieldName2, ".y);") //(String str0, String str1, String str2)

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncInt2
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, ".x = netBuffer.ReadInt32();") //(String str0, String str1)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat(snapshotFieldName2, ".y = netBuffer.ReadInt32();") //(String str0, String str1)

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncInt2
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_181C6F816
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_181C6F6E5
        endif

		if (".Equals(" == 0)
            goto INSN_181C6F836
        endif

		INSN_181C6F6E5:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_181C6F71B
        endif

		if (".Equals(" == 0)
            goto INSN_181C6F856
        endif

		INSN_181C6F71B:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_181C6F75F
        endif

		if (", " == 0)
            goto INSN_181C6F876
        endif

		INSN_181C6F75F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_181C6F795
        endif

		if (", " == 0)
            goto INSN_181C6F896
        endif

		INSN_181C6F795:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_181C6F7D9
        endif

		if (")" == 0)
            goto INSN_181C6F8B6
        endif

		INSN_181C6F7D9:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_181C6F816:

		INSN_181C6F836:

		INSN_181C6F856:

		INSN_181C6F876:

		INSN_181C6F896:

		INSN_181C6F8B6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncInt2
	static System.Boolean Equals(Unity.Mathematics.int2& var1, Unity.Mathematics.int2& var2)

		if (constant2 != constant1)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Int32 int32 = var2.y
		System.Boolean local4 = var1.y == int32
		return local4


