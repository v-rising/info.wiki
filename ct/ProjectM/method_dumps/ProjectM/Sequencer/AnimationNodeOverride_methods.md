Type: AnimationNodeOverride


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimationNodeOverride
	System.Int32 get_CurrentVersion()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimationNodeOverride
	System.Void AddGameObjectReferences(System.Collections.Generic.List`1<UnityEngine.GameObject> references)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimationNodeOverride
	static ProjectM.Sequencer.AnimationNodeOverride CreateNew(System.String nodeGuid)
		ProjectM.Sequencer.AnimationNodeOverride animationNodeOverride = new ProjectM.Sequencer.AnimationNodeOverride()

		animationNodeOverride..ctor()
		animationNodeOverride.NodeGuid = nodeGuid
		animationNodeOverride.UseOverride = False

		animationNodeOverride.SetCurrentVersion()
		return animationNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimationNodeOverride
	static ProjectM.Sequencer.AnimationNodeOverride CreateDefault()
		System.String empty = System.String.Empty
		ProjectM.Sequencer.AnimationNodeOverride animationNodeOverride = new ProjectM.Sequencer.AnimationNodeOverride()

		animationNodeOverride..ctor()
		animationNodeOverride.NodeGuid = empty
		animationNodeOverride.UseOverride = False

		animationNodeOverride.SetCurrentVersion()
		return animationNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimationNodeOverride
	System.Int32 GetDeterministicHash(UnityEngine.Object sourceAsset)
		ulong local2 = 0

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		System.Int32 hashCode = fullName.GetHashCode()

		..ctor(hashCode) //(Int32 seed)
		System.String animationName = this.AnimationName

		System.Int32 hashFromObjectIfNotNull = base.GetHashFromObjectIfNotNull(animationName) //(Object obj)

		if ( != local2)
		endif
        
		ulong local11 = 0

		System.Int32 int32 = .Generate(local11, hashFromObjectIfNotNull, local2) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)

		System.Int32 hashCode2 = .GetHashCode()
		System.Boolean useChestAimIk_Override = this.UseChestAimIk_Override
		hashFromObjectIfNotNull = hashCode2

		System.Int32 int322 = .Generate(int32, hashFromObjectIfNotNull, useChestAimIk_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int322

		[instruction error - managed method being called is null]
		System.Boolean useAnimationType_Override = this.UseAnimationType_Override
		hashFromObjectIfNotNull = int322

		System.Int32 int323 = .Generate(int32, hashFromObjectIfNotNull, useAnimationType_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int323

		System.Int32 hashCode3 = .GetHashCode()
		System.Boolean useBlendIn_Override = this.UseBlendIn_Override
		hashFromObjectIfNotNull = hashCode3

		System.Int32 int324 = .Generate(int32, hashFromObjectIfNotNull, useBlendIn_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int324

		System.Int32 hashCode4 = .GetHashCode()
		System.Boolean useBlendOut_Override = this.UseBlendOut_Override
		hashFromObjectIfNotNull = hashCode4

		System.Int32 int325 = .Generate(int32, hashFromObjectIfNotNull, useBlendOut_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int325

		System.Int32 hashCode5 = .GetHashCode()
		System.Boolean useBlendOutIfRunning_Override = this.UseBlendOutIfRunning_Override
		hashFromObjectIfNotNull = hashCode5

		System.Int32 int326 = .Generate(int32, hashFromObjectIfNotNull, useBlendOutIfRunning_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int326

		System.Int32 hashCode6 = .GetHashCode()
		System.Boolean useExitIfRunning_Override = this.UseExitIfRunning_Override
		hashFromObjectIfNotNull = hashCode6

		System.Int32 int327 = .Generate(int32, hashFromObjectIfNotNull, useExitIfRunning_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int327

		System.Int32 hashCode7 = .GetHashCode()
		System.Boolean useDuration_Override = this.UseDuration_Override
		hashFromObjectIfNotNull = hashCode7

		System.Int32 int328 = .Generate(int32, hashFromObjectIfNotNull, useDuration_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		return int328
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimationNodeOverride
	System.Void .ctor()

		base..ctor()
		return


