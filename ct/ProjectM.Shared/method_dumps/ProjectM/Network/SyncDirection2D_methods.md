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
                goto INSN_1836F3DE6
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_1836F3CB5
        endif

		if (".Equals(" == 0)
            goto INSN_1836F3E06
        endif

		INSN_1836F3CB5:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_1836F3CEB
        endif

		if (".Equals(" == 0)
            goto INSN_1836F3E26
        endif

		INSN_1836F3CEB:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_1836F3D2F
        endif

		if (", " == 0)
            goto INSN_1836F3E46
        endif

		INSN_1836F3D2F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_1836F3D65
        endif

		if (", " == 0)
            goto INSN_1836F3E66
        endif

		INSN_1836F3D65:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_1836F3DA9
        endif

		if (")" == 0)
            goto INSN_1836F3E86
        endif

		INSN_1836F3DA9:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_1836F3DE6:

		INSN_1836F3E06:

		INSN_1836F3E26:

		INSN_1836F3E46:

		INSN_1836F3E66:

		INSN_1836F3E86:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection2D
	static System.Boolean Equals(Unity.Mathematics.float2& var1, Unity.Mathematics.float2& var2)
		return True
		ulong local3 = 0
		return local3


