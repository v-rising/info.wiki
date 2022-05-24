Type: SyncDirection2D


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection2D
	System.Void .ctor(System.Int32 numOfBits, System.Boolean canBeZero, System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'float2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor()
		this._CanBeZero = canBeZero
		this._NumOfBits = numOfBits
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection2D
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.Int32 _NumOfBits = this._NumOfBits
		System.String snapshotFieldName = context.SnapshotFieldName

		if (this._CanBeZero == False)
		endif
        

		System.String string = System.String.Format("NetworkSync.WriteDirection2D(ref netBuffer, {0}, {1}, {2});", snapshotFieldName, _NumOfBits, "true") //(String format, Object arg0, Object arg1, Object arg2)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection2D
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.Int32 _NumOfBits = this._NumOfBits
		System.String snapshotFieldName = context.SnapshotFieldName

		if (this._CanBeZero == False)
		endif
        

		System.String string = System.String.Format("{0} = NetworkSync.ReadDirection2D(ref netBuffer, {1}, {2});", snapshotFieldName, _NumOfBits, "true") //(String format, Object arg0, Object arg1, Object arg2)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection2D
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_181C6A566
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_181C6A435
        endif

		if (".Equals(" == 0)
            goto INSN_181C6A586
        endif

		INSN_181C6A435:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_181C6A46B
        endif

		if (".Equals(" == 0)
            goto INSN_181C6A5A6
        endif

		INSN_181C6A46B:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_181C6A4AF
        endif

		if (", " == 0)
            goto INSN_181C6A5C6
        endif

		INSN_181C6A4AF:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_181C6A4E5
        endif

		if (", " == 0)
            goto INSN_181C6A5E6
        endif

		INSN_181C6A4E5:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_181C6A529
        endif

		if (")" == 0)
            goto INSN_181C6A606
        endif

		INSN_181C6A529:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_181C6A566:

		INSN_181C6A586:

		INSN_181C6A5A6:

		INSN_181C6A5C6:

		INSN_181C6A5E6:

		INSN_181C6A606:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection2D
	static System.Boolean Equals(Unity.Mathematics.float2& var1, Unity.Mathematics.float2& var2)
		return True
		ulong local3 = 0
		return local3


