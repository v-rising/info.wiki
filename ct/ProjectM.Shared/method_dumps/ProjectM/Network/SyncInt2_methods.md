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
                goto INSN_1836F9096
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_1836F8F65
        endif

		if (".Equals(" == 0)
            goto INSN_1836F90B6
        endif

		INSN_1836F8F65:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_1836F8F9B
        endif

		if (".Equals(" == 0)
            goto INSN_1836F90D6
        endif

		INSN_1836F8F9B:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_1836F8FDF
        endif

		if (", " == 0)
            goto INSN_1836F90F6
        endif

		INSN_1836F8FDF:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_1836F9015
        endif

		if (", " == 0)
            goto INSN_1836F9116
        endif

		INSN_1836F9015:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_1836F9059
        endif

		if (")" == 0)
            goto INSN_1836F9136
        endif

		INSN_1836F9059:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_1836F9096:

		INSN_1836F90B6:

		INSN_1836F90D6:

		INSN_1836F90F6:

		INSN_1836F9116:

		INSN_1836F9136:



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


