Type: SyncRangedFloat


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedFloat
	System.Void .ctor(System.Single min, System.Single max, System.Int32 decimals, ProjectM.Network.OverflowHandling overflowHandling, System.String fieldPostfix, System.String customSnapshotFieldName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor()
		this._Min = min
		this._Max = max
		this._Decimals = decimals
		this._OverflowHandling = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedFloat
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		System.Single _Min = this._Min
		System.Single _Max = this._Max
		System.Int32 _Decimals = this._Decimals

		System.String string = System.String.Concat("(float)", snapshotFieldName) //(String str0, String str1)
		ProjectM.Network.OverflowHandling _OverflowHandling = this._OverflowHandling

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedFloatCode(segment, _Min, _Max, _Decimals, string, _OverflowHandling) //(CodeSegment segment, Single min, Single max, Int32 decimals, String valuePath, OverflowHandling overflowHandling)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncRangedFloat
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		System.String snapshotFieldName = context.SnapshotFieldName
		System.Int32 _Decimals = this._Decimals
		System.Single _Max = this._Max
		System.Single _Min = this._Min

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedFloatCode(segment, _Min, _Max, _Decimals, snapshotFieldName) //(CodeSegment segment, Single min, Single max, Int32 decimals, String valuePath)
		return


