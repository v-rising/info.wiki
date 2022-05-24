Type: SyncDirection3D


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection3D
	System.Void .ctor(System.Int32 numOfBits, System.Boolean canBeZero, System.String fieldPostfix, System.String customSnapshotFieldName)

		this..ctor()
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection3D
	System.Void .ctor(System.Boolean twoD, System.Int32 numOfBits, System.Boolean canBeZero, System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'float3' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor()
		this._NumOfBits = numOfBits
		this._CanBeZero = canBeZero
		this._TwoD = twoD
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection3D
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		System.Int32 _NumOfBits = this._NumOfBits

		if (this._TwoD == False)
		else
		endif
        

		if (this._CanBeZero != False)
            goto INSN_181C6A8BF
        endif

		INSN_181C6A8BF:

		System.String string = System.String.Format("NetworkSync.WriteDirection2D(ref netBuffer, {0}.xz, {1}, {2});", snapshotFieldName, _NumOfBits, "false") //(String format, Object arg0, Object arg1, Object arg2)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection3D
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		System.Int32 _NumOfBits = this._NumOfBits

		if (this._TwoD == False)
		else
		endif
        

		if (this._CanBeZero != False)
            goto INSN_181C6A7CF
        endif

		INSN_181C6A7CF:

		System.String string = System.String.Format("{0}.xz = NetworkSync.ReadDirection2D(ref netBuffer, {1}, {2});", snapshotFieldName, _NumOfBits, "false") //(String format, Object arg0, Object arg1, Object arg2)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection3D
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_181C6AB36
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_181C6AA05
        endif

		if (".Equals(" == 0)
            goto INSN_181C6AB56
        endif

		INSN_181C6AA05:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_181C6AA3B
        endif

		if (".Equals(" == 0)
            goto INSN_181C6AB76
        endif

		INSN_181C6AA3B:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_181C6AA7F
        endif

		if (", " == 0)
            goto INSN_181C6AB96
        endif

		INSN_181C6AA7F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_181C6AAB5
        endif

		if (", " == 0)
            goto INSN_181C6ABB6
        endif

		INSN_181C6AAB5:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_181C6AAF9
        endif

		if (")" == 0)
            goto INSN_181C6ABD6
        endif

		INSN_181C6AAF9:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_181C6AB36:

		INSN_181C6AB56:

		INSN_181C6AB76:

		INSN_181C6AB96:

		INSN_181C6ABB6:

		INSN_181C6ABD6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncDirection3D
	static System.Boolean Equals(Unity.Mathematics.float3& var1, Unity.Mathematics.float3& var2)
		return True
		ulong local4 = 0
		return local4


