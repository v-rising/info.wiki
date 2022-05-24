Type: SyncTilePosition


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncTilePosition
	System.Void .ctor(ProjectM.Network.OverflowHandling rangeHandling, System.String fieldPostfix, System.String customSnapshotFieldName)
		System.Int32 local4 = rangeHandling.value__

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'int2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		this._OverflowHandling = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncTilePosition
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat("(int)", snapshotFieldName, ".x") //(String str0, String str1, String str2)
		ProjectM.Network.OverflowHandling _OverflowHandling = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode(segment, "0", "TileConstants.MAP_SIZE_IN_TILES", string, _OverflowHandling) //(CodeSegment segment, String min, String max, String valuePath, OverflowHandling overflowHandling)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat("(int)", snapshotFieldName2, ".y") //(String str0, String str1, String str2)
		ProjectM.Network.OverflowHandling _OverflowHandling2 = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode(segment, "0", "TileConstants.MAP_SIZE_IN_TILES", string2, _OverflowHandling2) //(CodeSegment segment, String min, String max, String valuePath, OverflowHandling overflowHandling)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncTilePosition
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName

		System.String string = System.String.Concat(snapshotFieldName, ".x") //(String str0, String str1)
		ulong local6 = 0

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode(segment, "0", "TileConstants.MAP_SIZE_IN_TILES", string, local6) //(CodeSegment segment, String min, String max, String valuePath, String castToType)
		System.String snapshotFieldName2 = context.SnapshotFieldName

		System.String string2 = System.String.Concat(snapshotFieldName2, ".y") //(String str0, String str1)

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode(segment, "0", "TileConstants.MAP_SIZE_IN_TILES", string2, local6) //(CodeSegment segment, String min, String max, String valuePath, String castToType)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncTilePosition
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)
		System.String[] local4 = new System.String[6]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName != 0)

		    if (fullName == 0)
                goto INSN_181C747E6
            endif
		endif
        
		local4[0] = fullName

		if (".Equals(" == 0)
            goto INSN_181C746B5
        endif

		if (".Equals(" == 0)
            goto INSN_181C74806
        endif

		INSN_181C746B5:
		local4[1] = ".Equals("

		if (variable1 == 0)
            goto INSN_181C746EB
        endif

		if (".Equals(" == 0)
            goto INSN_181C74826
        endif

		INSN_181C746EB:
		local4[2] = variable1

		if (", " == 0)
            goto INSN_181C7472F
        endif

		if (", " == 0)
            goto INSN_181C74846
        endif

		INSN_181C7472F:
		local4[3] = ", "

		if (variable2 == 0)
            goto INSN_181C74765
        endif

		if (", " == 0)
            goto INSN_181C74866
        endif

		INSN_181C74765:
		local4[4] = variable2

		if (")" == 0)
            goto INSN_181C747A9
        endif

		if (")" == 0)
            goto INSN_181C74886
        endif

		INSN_181C747A9:
		local4[5] = ")"

		System.String string = System.String.Concat(local4) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_181C747E6:

		INSN_181C74806:

		INSN_181C74826:

		INSN_181C74846:

		INSN_181C74866:

		INSN_181C74886:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncTilePosition
	static System.Boolean Equals(Unity.Mathematics.int2& var1, Unity.Mathematics.int2& var2)

		if (constant2 != constant1)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Int32 int32 = var2.y
		System.Boolean local4 = var1.y == int32
		return local4


