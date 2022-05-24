Type: SyncRangedInt


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedInt
	System.Void .ctor(System.Int32 min, System.Int32 max, ProjectM.Network.OverflowHandling overflowHandling, System.String fieldPostfix, System.String customSnapshotFieldName)
		System.Int32 local6 = overflowHandling.value__

		if (constant1 == 0)
		endif
        

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor()
		this._Max = max
		this._OverflowHandling = local6
		this._Min = min
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedInt
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		System.Int32 _Min = this._Min
		System.Int32 _Max = this._Max

		System.String string = System.String.Concat("(int)", snapshotFieldName) //(String str0, String str1)
		ProjectM.Network.OverflowHandling _OverflowHandling = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode(segment, _Min, _Max, string, _OverflowHandling) //(CodeSegment segment, Int32 min, Int32 max, String valuePath, OverflowHandling overflowHandling)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedInt
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		System.Int32 _Max = this._Max
		ulong local5 = 0
		System.Int32 _Min = this._Min

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode(segment, _Min, _Max, snapshotFieldName, local5) //(CodeSegment segment, Int32 min, Int32 max, String valuePath, String castToType)
		return


