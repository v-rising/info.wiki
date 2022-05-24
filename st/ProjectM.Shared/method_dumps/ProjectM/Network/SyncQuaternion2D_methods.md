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
                goto INSN_181C72346
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_181C72215
        endif

		if (".Equals(" == 0)
            goto INSN_181C72366
        endif

		INSN_181C72215:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_181C7224B
        endif

		if (".Equals(" == 0)
            goto INSN_181C72386
        endif

		INSN_181C7224B:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_181C7228F
        endif

		if (", " == 0)
            goto INSN_181C723A6
        endif

		INSN_181C7228F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_181C722C5
        endif

		if (", " == 0)
            goto INSN_181C723C6
        endif

		INSN_181C722C5:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_181C72309
        endif

		if (")" == 0)
            goto INSN_181C723E6
        endif

		INSN_181C72309:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_181C72346:

		INSN_181C72366:

		INSN_181C72386:

		INSN_181C723A6:

		INSN_181C723C6:

		INSN_181C723E6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncQuaternion2D
	static System.Boolean Equals(Unity.Mathematics.quaternion& var1, Unity.Mathematics.quaternion& var2)
		return True
		ulong local3 = 0
		return local3


