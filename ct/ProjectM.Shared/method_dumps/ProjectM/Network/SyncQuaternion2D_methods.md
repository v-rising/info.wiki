Type: SyncQuaternion2D


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion2D
	System.Void .ctor(System.Int32 numOfBits, System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'quaternion' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		this._NumOfBits = numOfBits
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion2D
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.Int32 _NumOfBits = this._NumOfBits
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Format("NetworkSync.WriteQuaternion2D(ref netBuffer, {0}, {1});", snapshotFieldName, _NumOfBits) //(String format, Object arg0, Object arg1)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion2D
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.Int32 _NumOfBits = this._NumOfBits
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Format("{0} = NetworkSync.ReadQuaternion2D(ref netBuffer, {1});", snapshotFieldName, _NumOfBits) //(String format, Object arg0, Object arg1)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion2D
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_1836FBBC6
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_1836FBA95
        endif

		if (".Equals(" == 0)
            goto INSN_1836FBBE6
        endif

		INSN_1836FBA95:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_1836FBACB
        endif

		if (".Equals(" == 0)
            goto INSN_1836FBC06
        endif

		INSN_1836FBACB:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_1836FBB0F
        endif

		if (", " == 0)
            goto INSN_1836FBC26
        endif

		INSN_1836FBB0F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_1836FBB45
        endif

		if (", " == 0)
            goto INSN_1836FBC46
        endif

		INSN_1836FBB45:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_1836FBB89
        endif

		if (")" == 0)
            goto INSN_1836FBC66
        endif

		INSN_1836FBB89:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_1836FBBC6:

		INSN_1836FBBE6:

		INSN_1836FBC06:

		INSN_1836FBC26:

		INSN_1836FBC46:

		INSN_1836FBC66:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion2D
	static System.Boolean Equals(Unity.Mathematics.quaternion& var1, Unity.Mathematics.quaternion& var2)
		return True
		ulong local3 = 0
		return local3


