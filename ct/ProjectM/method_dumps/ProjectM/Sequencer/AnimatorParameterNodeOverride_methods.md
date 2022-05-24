Type: AnimatorParameterNodeOverride


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterNodeOverride
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterNodeOverride
	System.Void AddGameObjectReferences(System.Collections.Generic.List`1<UnityEngine.GameObject> references)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterNodeOverride
	static ProjectM.Sequencer.AnimatorParameterNodeOverride CreateNew(System.String nodeGuid)
		ProjectM.Sequencer.AnimatorParameterNodeOverride animatorParameterNodeOverride = new ProjectM.Sequencer.AnimatorParameterNodeOverride()

		animatorParameterNodeOverride..ctor()
		animatorParameterNodeOverride.NodeGuid = nodeGuid
		animatorParameterNodeOverride.UseOverride = False
		animatorParameterNodeOverride.UseParameterName_Override = False
		animatorParameterNodeOverride.ParameterName_Override = "parameter-name"
		animatorParameterNodeOverride.UseParameterType_Override = False
		animatorParameterNodeOverride.ParameterType_Override = 0
		animatorParameterNodeOverride.ParamterFloat_Override = 1
		animatorParameterNodeOverride.ParamterInt_Override = 1
		animatorParameterNodeOverride.ParamterBool_Override = False

		animatorParameterNodeOverride.SetCurrentVersion()
		return animatorParameterNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterNodeOverride
	static ProjectM.Sequencer.AnimatorParameterNodeOverride CreateDefault()
		System.String empty = System.String.Empty
		ProjectM.Sequencer.AnimatorParameterNodeOverride animatorParameterNodeOverride = new ProjectM.Sequencer.AnimatorParameterNodeOverride()

		animatorParameterNodeOverride..ctor()
		animatorParameterNodeOverride.NodeGuid = empty
		animatorParameterNodeOverride.UseOverride = False
		animatorParameterNodeOverride.UseParameterName_Override = False
		animatorParameterNodeOverride.ParameterName_Override = "parameter-name"
		animatorParameterNodeOverride.UseParameterType_Override = False
		animatorParameterNodeOverride.ParameterType_Override = 0
		animatorParameterNodeOverride.ParamterFloat_Override = 1
		animatorParameterNodeOverride.ParamterInt_Override = 1
		animatorParameterNodeOverride.ParamterBool_Override = False

		animatorParameterNodeOverride.SetCurrentVersion()
		return animatorParameterNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterNodeOverride
	System.Int32 GetDeterministicHash(UnityEngine.Object sourceAsset)
		ulong local2 = 0

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		System.Int32 hashCode = fullName.GetHashCode()

		..ctor(hashCode) //(Int32 seed)
		System.String gUID = this.GUID

		System.Int32 hashFromObjectIfNotNull = base.GetHashFromObjectIfNotNull(gUID) //(Object obj)
		System.Boolean useOverride = this.UseOverride
		ulong local12 = 0

		System.Int32 int32 = .Generate(local12, hashFromObjectIfNotNull, useOverride) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		System.String parameterName_Override = this.ParameterName_Override

		System.Int32 hashCode2 = parameterName_Override.GetHashCode()
		System.Boolean useParameterName_Override = this.UseParameterName_Override

		System.Int32 int322 = .Generate(int32, hashCode2, useParameterName_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int322

		[instruction error - managed method being called is null]
		System.Boolean useParameterType_Override = this.UseParameterType_Override
		hashCode2 = int322

		System.Int32 int323 = .Generate(int32, hashCode2, useParameterType_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int323

		System.Int32 hashCode3 = .GetHashCode()
		System.Boolean useParameterType_Override2 = this.UseParameterType_Override
		hashCode2 = hashCode3

		System.Int32 int324 = .Generate(int32, hashCode2, useParameterType_Override2) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int324

		[instruction error - managed method being called is null]
		System.Boolean useParameterType_Override3 = this.UseParameterType_Override
		hashCode2 = int324

		System.Int32 int325 = .Generate(int32, hashCode2, useParameterType_Override3) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int325

		System.Int32 hashCode4 = .GetHashCode()
		System.Boolean useParameterType_Override4 = this.UseParameterType_Override
		hashCode2 = hashCode4

		System.Int32 int326 = .Generate(int32, hashCode2, useParameterType_Override4) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int326

		System.Int32 hashCode5 = .GetHashCode()
		System.Boolean useDuration_Override = this.UseDuration_Override
		hashCode2 = hashCode5

		System.Int32 int327 = .Generate(int32, hashCode2, useDuration_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		return int327
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterNodeOverride
	System.Void .ctor()

		base..ctor()
		return


