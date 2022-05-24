Type: SyncAttribute


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.Boolean IsEntityField()
		System.Type fieldType = this.FieldType

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Entity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = fieldType.Equals(typeFromHandle) //(Object obj)

		if (boolean == False)
		    System.Type fieldType2 = this.FieldType

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'NetworkedEntity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean2 = fieldType2.Equals(typeFromHandle2) //(Object obj)

		    if (boolean2 == False)
		        System.Type fieldType3 = this.FieldType

		        System.Boolean boolean3 = fieldType3.Equals(boolean2) //(Object obj)
		        return boolean3
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.Boolean IsNetworkedEntityField()
		System.Type fieldType = this.FieldType

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'NetworkedEntity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = fieldType.Equals(typeFromHandle) //(Object obj)

		if (boolean != False)
		    return True
		endif
        
		System.Type fieldType2 = this.FieldType

		System.Boolean boolean2 = fieldType2.Equals(boolean) //(Object obj)
		return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.Void .ctor(System.Type fieldType, System.String subFieldPostfix, System.String customSnapshotFieldName)

		base..ctor()
		this.FieldType = fieldType
		this.CustomSnapshotFieldName = customSnapshotFieldName
		this.SubFieldPostfix = subFieldPostfix



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.Type GetSnapshotFieldType(System.Reflection.FieldInfo targetField)

		System.Reflection.FieldAttributes attributes = targetField.Attributes
		return attributes
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.Void GenerateBeforeBufferSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.Void GenerateBeforeBufferDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.Void GenerateCopyToSnapshotCode(ProjectM.CodeGeneration.CodeSegment segment, System.String snapshotFieldName, System.String fullRealFieldName)

		System.String string = System.String.Concat(snapshotFieldName, " = ", fullRealFieldName, ";") //(String str0, String str1, String str2, String str3)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.Void GenerateCopyFromSnapshotCode(ProjectM.CodeGeneration.CodeSegment segment, System.String snapshotFieldName, System.String fullRealFieldName)

		System.String string = System.String.Concat(fullRealFieldName, " = ", snapshotFieldName, ";") //(String str0, String str1, String str2, String str3)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)

		System.String string = System.String.Concat(variable1, ".Equals(", variable2, ")") //(String str0, String str1, String str2, String str3)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.Void SerializeAdditionalSettingsForComparison(System.Reflection.FieldInfo targetField, System.IO.BinaryWriter writer)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncAttribute
	System.Void SerializeSettingsForComparison(System.Reflection.FieldInfo targetField, System.IO.BinaryWriter writer)

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		writer.Write(fullName) //(String value)
		System.String subFieldPostfix = this.SubFieldPostfix

		writer.Write(subFieldPostfix) //(String value)
		System.String customSnapshotFieldName = this.CustomSnapshotFieldName

		writer.Write(customSnapshotFieldName) //(String value)
		System.Type fieldType = this.FieldType

		if (fieldType != 0)

		    System.String fullName2 = fieldType.FullName

		    if (fullName2 != 0)
                goto INSN_1845332DD
            endif
		endif
        

		INSN_1845332DD:

		writer.Write("") //(String value)

		this.GenerateDeserializeCode()
		return
		throw new System.NullReferenceException()


