Type: SyncQuaternion


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'quaternion' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("netBuffer.Write((float)", snapshotFieldName, ".value.x);") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat("netBuffer.Write((float)", snapshotFieldName2, ".value.y);") //(String str0, String str1, String str2)

		segment.Row(string2) //(String row)
		System.String snapshotFieldName3 = context.SnapshotFieldName

		System.String string3 = System.String.Concat("netBuffer.Write((float)", snapshotFieldName3, ".value.z);") //(String str0, String str1, String str2)

		segment.Row(string3) //(String row)
		System.String snapshotFieldName4 = context.SnapshotFieldName

		System.String string4 = System.String.Concat("netBuffer.Write((float)", snapshotFieldName4, ".value.w);") //(String str0, String str1, String str2)

		segment.Row(string4) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, ".value.x = netBuffer.ReadFloat();") //(String str0, String str1)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat(snapshotFieldName2, ".value.y = netBuffer.ReadFloat();") //(String str0, String str1)

		segment.Row(string2) //(String row)
		System.String snapshotFieldName3 = context.SnapshotFieldName

		System.String string3 = System.String.Concat(snapshotFieldName3, ".value.z = netBuffer.ReadFloat();") //(String str0, String str1)

		segment.Row(string3) //(String row)
		System.String snapshotFieldName4 = context.SnapshotFieldName

		System.String string4 = System.String.Concat(snapshotFieldName4, ".value.w = netBuffer.ReadFloat();") //(String str0, String str1)

		segment.Row(string4) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_1836FC196
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_1836FC065
        endif

		if (".Equals(" == 0)
            goto INSN_1836FC1B6
        endif

		INSN_1836FC065:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_1836FC09B
        endif

		if (".Equals(" == 0)
            goto INSN_1836FC1D6
        endif

		INSN_1836FC09B:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_1836FC0DF
        endif

		if (", " == 0)
            goto INSN_1836FC1F6
        endif

		INSN_1836FC0DF:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_1836FC115
        endif

		if (", " == 0)
            goto INSN_1836FC216
        endif

		INSN_1836FC115:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_1836FC159
        endif

		if (")" == 0)
            goto INSN_1836FC236
        endif

		INSN_1836FC159:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_1836FC196:

		INSN_1836FC1B6:

		INSN_1836FC1D6:

		INSN_1836FC1F6:

		INSN_1836FC216:

		INSN_1836FC236:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion
	static System.Boolean Equals(Unity.Mathematics.quaternion& var1, Unity.Mathematics.quaternion& var2)
		return True
		ulong local3 = 0
		return local3


