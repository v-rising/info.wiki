Type: SyncFloat3


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncFloat3
	System.Void .ctor(System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'float3' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncFloat3
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("netBuffer.Write((float)", snapshotFieldName, ".x);") //(String str0, String str1, String str2)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat("netBuffer.Write((float)", snapshotFieldName2, ".y);") //(String str0, String str1, String str2)

		segment.Row(string2) //(String row)
		System.String snapshotFieldName3 = context.SnapshotFieldName

		System.String string3 = System.String.Concat("netBuffer.Write((float)", snapshotFieldName3, ".z);") //(String str0, String str1, String str2)

		segment.Row(string3) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncFloat3
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, ".x = netBuffer.ReadFloat();") //(String str0, String str1)

		segment.Row(string) //(String row)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat(snapshotFieldName2, ".y = netBuffer.ReadFloat();") //(String str0, String str1)

		segment.Row(string2) //(String row)
		System.String snapshotFieldName3 = context.SnapshotFieldName

		System.String string3 = System.String.Concat(snapshotFieldName3, ".z = netBuffer.ReadFloat();") //(String str0, String str1)

		segment.Row(string3) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncFloat3
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_181C6EC06
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_181C6EAD5
        endif

		if (".Equals(" == 0)
            goto INSN_181C6EC26
        endif

		INSN_181C6EAD5:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_181C6EB0B
        endif

		if (".Equals(" == 0)
            goto INSN_181C6EC46
        endif

		INSN_181C6EB0B:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_181C6EB4F
        endif

		if (", " == 0)
            goto INSN_181C6EC66
        endif

		INSN_181C6EB4F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_181C6EB85
        endif

		if (", " == 0)
            goto INSN_181C6EC86
        endif

		INSN_181C6EB85:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_181C6EBC9
        endif

		if (")" == 0)
            goto INSN_181C6ECA6
        endif

		INSN_181C6EBC9:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_181C6EC06:

		INSN_181C6EC26:

		INSN_181C6EC46:

		INSN_181C6EC66:

		INSN_181C6EC86:

		INSN_181C6ECA6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncFloat3
	static System.Boolean Equals(Unity.Mathematics.float3& var1, Unity.Mathematics.float3& var2)
		System.Single single = var1.z
		System.Single single2 = var2.z
		return True
		ulong local4 = 0
		return local4


