Type: SyncFloat2


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncFloat2
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'float2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncFloat2
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("netBuffer.Write((float)", snapshotFieldName, ".x);") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat("netBuffer.Write((float)", snapshotFieldName2, ".y);") //(String str0, String str1, String str2)

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncFloat2
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, ".x = netBuffer.ReadFloat();") //(String str0, String str1)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat(snapshotFieldName2, ".y = netBuffer.ReadFloat();") //(String str0, String str1)

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncFloat2
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_1836F7ED6
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_1836F7DA5
        endif

		if (".Equals(" == 0)
            goto INSN_1836F7EF6
        endif

		INSN_1836F7DA5:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_1836F7DDB
        endif

		if (".Equals(" == 0)
            goto INSN_1836F7F16
        endif

		INSN_1836F7DDB:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_1836F7E1F
        endif

		if (", " == 0)
            goto INSN_1836F7F36
        endif

		INSN_1836F7E1F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_1836F7E55
        endif

		if (", " == 0)
            goto INSN_1836F7F56
        endif

		INSN_1836F7E55:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_1836F7E99
        endif

		if (")" == 0)
            goto INSN_1836F7F76
        endif

		INSN_1836F7E99:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_1836F7ED6:

		INSN_1836F7EF6:

		INSN_1836F7F16:

		INSN_1836F7F36:

		INSN_1836F7F56:

		INSN_1836F7F76:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncFloat2
	static System.Boolean Equals(Unity.Mathematics.float2& var1, Unity.Mathematics.float2& var2)
		return True
		ulong local3 = 0
		return local3


