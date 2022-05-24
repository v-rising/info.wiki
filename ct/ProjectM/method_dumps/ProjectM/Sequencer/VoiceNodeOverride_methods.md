Type: VoiceNodeOverride


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceNodeOverride
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceNodeOverride
	System.Void AddGameObjectReferences(System.Collections.Generic.List`1<UnityEngine.GameObject> references)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceNodeOverride
	static ProjectM.Sequencer.VoiceNodeOverride CreateNew(System.String nodeGuid)
		ProjectM.Sequencer.VoiceNodeOverride voiceNodeOverride = new ProjectM.Sequencer.VoiceNodeOverride()

		voiceNodeOverride..ctor()
		voiceNodeOverride.NodeGuid = nodeGuid
		voiceNodeOverride.UseOverride = False

		voiceNodeOverride.SetCurrentVersion()
		return voiceNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceNodeOverride
	static ProjectM.Sequencer.VoiceNodeOverride CreateDefault()
		System.String empty = System.String.Empty
		ProjectM.Sequencer.VoiceNodeOverride voiceNodeOverride = new ProjectM.Sequencer.VoiceNodeOverride()

		voiceNodeOverride..ctor()
		voiceNodeOverride.NodeGuid = empty
		voiceNodeOverride.UseOverride = False

		voiceNodeOverride.SetCurrentVersion()
		return voiceNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceNodeOverride
	System.Int32 GetDeterministicHash(UnityEngine.Object sourceAsset)
		ulong local2 = 0

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		System.Int32 hashCode = fullName.GetHashCode()

		..ctor(hashCode) //(Int32 seed)
		ProjectM.VoiceOverType voiceOverType_Override = this.VoiceOverType_Override
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(voiceOverType_Override, local10) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.VoiceOverType voiceOverType_Override2 = this.VoiceOverType_Override
		    System.String _Guid = voiceOverType_Override2._Guid

		    ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)

		    [instruction error - managed method being called is null]
		else
		endif
        
		System.Boolean useOverride = this.UseOverride
		ulong local18 = 0

		System.Int32 int32 = .Generate(local18, local2, useOverride) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)

		System.Int32 hashCode2 = .GetHashCode()
		System.Boolean useDuration_Override = this.UseDuration_Override

		System.Int32 int322 = .Generate(int32, hashCode2, useDuration_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		return int322
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceNodeOverride
	System.Void .ctor()

		base..ctor()
		return


