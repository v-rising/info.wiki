Type: SyncRangedInt2


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedInt2
	System.Void .ctor(System.Int32 min, System.Int32 max, ProjectM.Network.OverflowHandling overflowHandling, System.String fieldPostfix, System.String customSnapshotFieldName)
		System.Int32 local6 = overflowHandling.value__

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'int2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor()
		this._Min = min
		this._Max = max
		this._OverflowHandling = local6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedInt2
	System.Void .ctor(System.Int32 minX, System.Int32 minY, System.Int32 maxX, System.Int32 maxY, ProjectM.Network.OverflowHandling overflowHandling, System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'int2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor()
		this._Min = minX
		this._Max = maxX
		this._OverflowHandling = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedInt2
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		Unity.Mathematics.int2 _Min = this._Min
		Unity.Mathematics.int2 _Max = this._Max

		System.String string = System.String.Concat("(int)", snapshotFieldName, ".x") //(String str0, String str1, String str2)
		ProjectM.Network.OverflowHandling _OverflowHandling = this._OverflowHandling
		System.Int32 local10 = _Max.x
		System.Int32 local11 = _Min.x

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode(segment, local11, local10, string, _OverflowHandling) //(CodeSegment segment, Int32 min, Int32 max, String valuePath, OverflowHandling overflowHandling)
		System.String snapshotFieldName2 = context.SnapshotFieldName
		System.Int32 int32 = this._Min.y
		System.Int32 int322 = this._Max.y

		System.String string2 = System.String.Concat("(int)", snapshotFieldName2, ".y") //(String str0, String str1, String str2)
		ProjectM.Network.OverflowHandling _OverflowHandling2 = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode(segment, int32, int322, string2, _OverflowHandling2) //(CodeSegment segment, Int32 min, Int32 max, String valuePath, OverflowHandling overflowHandling)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedInt2
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		Unity.Mathematics.int2 _Min = this._Min
		Unity.Mathematics.int2 _Max = this._Max

		System.String string = System.String.Concat(snapshotFieldName, ".x") //(String str0, String str1)
		ulong local8 = 0
		System.Int32 local9 = _Max.x
		System.Int32 local10 = _Min.x

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode(segment, local10, local9, string, local8) //(CodeSegment segment, Int32 min, Int32 max, String valuePath, String castToType)
		System.String snapshotFieldName2 = context.SnapshotFieldName
		System.Int32 int32 = this._Min.y
		System.Int32 int322 = this._Max.y

		System.String string2 = System.String.Concat(snapshotFieldName2, ".y") //(String str0, String str1)

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode(segment, int32, int322, string2, local8) //(CodeSegment segment, Int32 min, Int32 max, String valuePath, String castToType)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedInt2
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_1836FD1E6
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_1836FD0B5
        endif

		if (".Equals(" == 0)
            goto INSN_1836FD206
        endif

		INSN_1836FD0B5:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_1836FD0EB
        endif

		if (".Equals(" == 0)
            goto INSN_1836FD226
        endif

		INSN_1836FD0EB:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_1836FD12F
        endif

		if (", " == 0)
            goto INSN_1836FD246
        endif

		INSN_1836FD12F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_1836FD165
        endif

		if (", " == 0)
            goto INSN_1836FD266
        endif

		INSN_1836FD165:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_1836FD1A9
        endif

		if (")" == 0)
            goto INSN_1836FD286
        endif

		INSN_1836FD1A9:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_1836FD1E6:

		INSN_1836FD206:

		INSN_1836FD226:

		INSN_1836FD246:

		INSN_1836FD266:

		INSN_1836FD286:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedInt2
	static System.Boolean Equals(Unity.Mathematics.int2& var1, Unity.Mathematics.int2& var2)

		if (constant2 != constant1)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Int32 int32 = var2.y
		System.Boolean local4 = var1.y == int32
		return local4


