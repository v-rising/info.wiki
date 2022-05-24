Type: SoundNodeOverride


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundNodeOverride
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundNodeOverride
	System.Void AddGameObjectReferences(System.Collections.Generic.List`1<UnityEngine.GameObject> references)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundNodeOverride
	static ProjectM.Sequencer.SoundNodeOverride CreateNew(System.String nodeGuid)
		ProjectM.Sequencer.SoundNodeOverride soundNodeOverride = new ProjectM.Sequencer.SoundNodeOverride()

		soundNodeOverride..ctor()
		soundNodeOverride.NodeGuid = nodeGuid
		ulong local3 = 0
		soundNodeOverride.UseOverride = False
		soundNodeOverride.Volume_Override = local3
		soundNodeOverride.UsePitch_Override = local3
		soundNodeOverride.Pitch_Override = local3
		soundNodeOverride.UseMinDistance_Override = local3
		soundNodeOverride.MinDistance_Override = local3
		soundNodeOverride.UseMaxDistance_Override = local3
		soundNodeOverride.MaxDistance_Override = local3
		soundNodeOverride.UseVolume_Override = False

		soundNodeOverride.SetCurrentVersion()
		return soundNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundNodeOverride
	static ProjectM.Sequencer.SoundNodeOverride CreateDefault()
		System.String empty = System.String.Empty
		ProjectM.Sequencer.SoundNodeOverride soundNodeOverride = new ProjectM.Sequencer.SoundNodeOverride()

		soundNodeOverride..ctor()
		soundNodeOverride.NodeGuid = empty
		ulong local3 = 0
		soundNodeOverride.UseOverride = False
		soundNodeOverride.Volume_Override = local3
		soundNodeOverride.UsePitch_Override = local3
		soundNodeOverride.Pitch_Override = local3
		soundNodeOverride.UseMinDistance_Override = local3
		soundNodeOverride.MinDistance_Override = local3
		soundNodeOverride.UseMaxDistance_Override = local3
		soundNodeOverride.MaxDistance_Override = local3
		soundNodeOverride.UseVolume_Override = False

		soundNodeOverride.SetCurrentVersion()
		return soundNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundNodeOverride
	System.Int32 GetDeterministicHash(UnityEngine.Object sourceAsset)
		ulong local2 = 0

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		System.Int32 hashCode = fullName.GetHashCode()

		..ctor(hashCode) //(Int32 seed)
		Stunlock.Fmod.FmodEvent event = this.Event

		System.Int32 hashFromObjectIfNotNull = base.GetHashFromObjectIfNotNull(event) //(Object obj)

		if ( != local2)
		endif
        
		ulong local11 = 0

		System.Int32 int32 = .Generate(local11, hashFromObjectIfNotNull, local2) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)

		System.Int32 hashCode2 = .GetHashCode()
		System.Boolean usePitch_Override = this.UsePitch_Override
		hashFromObjectIfNotNull = hashCode2

		System.Int32 int322 = .Generate(int32, hashFromObjectIfNotNull, usePitch_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int322

		System.Int32 hashCode3 = .GetHashCode()
		System.Boolean useVolume_Override = this.UseVolume_Override
		hashFromObjectIfNotNull = hashCode3

		System.Int32 int323 = .Generate(int32, hashFromObjectIfNotNull, useVolume_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int323

		System.Int32 hashCode4 = .GetHashCode()
		System.Boolean useForceStop_Override = this.UseForceStop_Override
		hashFromObjectIfNotNull = hashCode4

		System.Int32 int324 = .Generate(int32, hashFromObjectIfNotNull, useForceStop_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int324

		System.Int32 hashCode5 = .GetHashCode()
		System.Boolean useCueOnStop_Override = this.UseCueOnStop_Override
		hashFromObjectIfNotNull = hashCode5

		System.Int32 int325 = .Generate(int32, hashFromObjectIfNotNull, useCueOnStop_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int325

		System.Int32 hashCode6 = .GetHashCode()
		System.Boolean useMinDistance_Override = this.UseMinDistance_Override
		hashFromObjectIfNotNull = hashCode6

		System.Int32 int326 = .Generate(int32, hashFromObjectIfNotNull, useMinDistance_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int326

		System.Int32 hashCode7 = .GetHashCode()
		System.Boolean useMaxDistance_Override = this.UseMaxDistance_Override
		hashFromObjectIfNotNull = hashCode7

		System.Int32 int327 = .Generate(int32, hashFromObjectIfNotNull, useMaxDistance_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		int32 = int327

		System.Int32 hashCode8 = .GetHashCode()
		System.Boolean useDuration_Override = this.UseDuration_Override
		hashFromObjectIfNotNull = hashCode8

		System.Int32 int328 = .Generate(int32, hashFromObjectIfNotNull, useDuration_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		return int328
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SoundNodeOverride
	System.Void .ctor()

		base..ctor()
		return


