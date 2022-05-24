Type: SyncRangedFloat2


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedFloat2
	System.Void .ctor(System.Single min, System.Single max, System.Int32 decimals, ProjectM.Network.OverflowHandling overflowHandling, System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'float2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor()
		this._Min = min
		this._Min.y = min
		this._Max = max
		this._Max.y = max
		this._Decimals = decimals
		this._OverflowHandling = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedFloat2
	System.Void .ctor(System.Single minX, System.Single minY, System.Single maxX, System.Single maxY, System.Int32 decimals, ProjectM.Network.OverflowHandling overflowHandling, System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'float2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor()
		this._Decimals = 0
		this._Min = minX
		this._Min.y = minY
		this._Max = maxX
		this._OverflowHandling = 0
		this._Max.y = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedFloat2
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("(float)", snapshotFieldName, ".x") //(String str0, String str1, String str2)
		ProjectM.Network.OverflowHandling _OverflowHandling = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedFloatCode()
		System.String snapshotFieldName2 = context.SnapshotFieldName
		System.Single single = this._Min.y
		System.Single single2 = this._Max.y
		System.Int32 _Decimals = this._Decimals

		System.String string2 = System.String.Concat("(float)", snapshotFieldName2, ".y") //(String str0, String str1, String str2)
		ProjectM.Network.OverflowHandling _OverflowHandling2 = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedFloatCode(segment, single, single2, _Decimals, string2, _OverflowHandling2) //(CodeSegment segment, Single min, Single max, Int32 decimals, String valuePath, OverflowHandling overflowHandling)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedFloat2
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		System.Int32 _Decimals = this._Decimals

		System.String string = System.String.Concat(snapshotFieldName, ".x") //(String str0, String str1)

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedFloatCode()
		System.String snapshotFieldName2 = context.SnapshotFieldName
		System.Single single = this._Min.y
		System.Single single2 = this._Max.y

		System.String string2 = System.String.Concat(snapshotFieldName2, ".y") //(String str0, String str1)
		_Decimals = local14

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedFloatCode(segment, single, single2, _Decimals, string2) //(CodeSegment segment, Single min, Single max, Int32 decimals, String valuePath)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedFloat2
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_1836FC936
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_1836FC805
        endif

		if (".Equals(" == 0)
            goto INSN_1836FC956
        endif

		INSN_1836FC805:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_1836FC83B
        endif

		if (".Equals(" == 0)
            goto INSN_1836FC976
        endif

		INSN_1836FC83B:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_1836FC87F
        endif

		if (", " == 0)
            goto INSN_1836FC996
        endif

		INSN_1836FC87F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_1836FC8B5
        endif

		if (", " == 0)
            goto INSN_1836FC9B6
        endif

		INSN_1836FC8B5:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_1836FC8F9
        endif

		if (")" == 0)
            goto INSN_1836FC9D6
        endif

		INSN_1836FC8F9:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_1836FC936:

		INSN_1836FC956:

		INSN_1836FC976:

		INSN_1836FC996:

		INSN_1836FC9B6:

		INSN_1836FC9D6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedFloat2
	static System.Boolean Equals(Unity.Mathematics.float2& var1, Unity.Mathematics.float2& var2)
		return True
		ulong local3 = 0
		return local3


