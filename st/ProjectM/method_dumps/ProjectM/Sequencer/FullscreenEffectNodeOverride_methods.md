Type: FullscreenEffectNodeOverride


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectNodeOverride
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectNodeOverride
	System.Void AddGameObjectReferences(System.Collections.Generic.List`1<UnityEngine.GameObject> references)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectNodeOverride
	static ProjectM.Sequencer.FullscreenEffectNodeOverride CreateNew(System.String nodeGuid)
		ProjectM.Sequencer.FullscreenEffectNodeOverride fullscreenEffectNodeOverride = new ProjectM.Sequencer.FullscreenEffectNodeOverride()

		fullscreenEffectNodeOverride..ctor()
		fullscreenEffectNodeOverride.NodeGuid = nodeGuid
		ulong local3 = 0
		fullscreenEffectNodeOverride.UseOverride = False
		fullscreenEffectNodeOverride.FadeIn_Override = local3
		fullscreenEffectNodeOverride.UseFadeOut_Override = local3
		fullscreenEffectNodeOverride.FadeOut_Override = local3
		fullscreenEffectNodeOverride.UseImportance_Override = local3
		fullscreenEffectNodeOverride.Importance_Override = local3
		fullscreenEffectNodeOverride.UseWeight_Override = local3
		fullscreenEffectNodeOverride.Weight_Override = local3
		fullscreenEffectNodeOverride.UseFadeIn_Override = False

		fullscreenEffectNodeOverride.SetCurrentVersion()
		return fullscreenEffectNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectNodeOverride
	static ProjectM.Sequencer.FullscreenEffectNodeOverride CreateDefault()
		System.String empty = System.String.Empty
		ProjectM.Sequencer.FullscreenEffectNodeOverride fullscreenEffectNodeOverride = new ProjectM.Sequencer.FullscreenEffectNodeOverride()

		fullscreenEffectNodeOverride..ctor()
		fullscreenEffectNodeOverride.NodeGuid = empty
		ulong local3 = 0
		fullscreenEffectNodeOverride.UseOverride = False
		fullscreenEffectNodeOverride.FadeIn_Override = local3
		fullscreenEffectNodeOverride.UseFadeOut_Override = local3
		fullscreenEffectNodeOverride.FadeOut_Override = local3
		fullscreenEffectNodeOverride.UseImportance_Override = local3
		fullscreenEffectNodeOverride.Importance_Override = local3
		fullscreenEffectNodeOverride.UseWeight_Override = local3
		fullscreenEffectNodeOverride.Weight_Override = local3
		fullscreenEffectNodeOverride.UseFadeIn_Override = False

		fullscreenEffectNodeOverride.SetCurrentVersion()
		return fullscreenEffectNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectNodeOverride
	System.Int32 GetDeterministicHash(UnityEngine.Object sourceAsset)
		ulong local2 = 0

		if ( != local2)

		    if (this.Profile != local2)
		        System.String gUID = this.GUID

		        [instruction error - managed method being called is null]

		        if ("{0} has missing override GUID, has this asset not been patched? Try manually patching this asset!" != 0)

		            System.String string = System.String.Format("{0} has missing override GUID, has this asset not been patched? Try manually patching this asset!", sourceAsset) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string, sourceAsset) //(Object message, Object context)
		            ulong local8 = 0
		            return local8
		        endif
                

		        System.Type type = base.GetType()

		        System.String fullName = type.FullName

		        System.Int32 hashCode = fullName.GetHashCode()

		        ..ctor(hashCode) //(Int32 seed)
		        System.String gUID2 = this.GUID

		        System.Int32 hashFromObjectIfNotNull = base.GetHashFromObjectIfNotNull(gUID2) //(Object obj)
		        System.Boolean useOverride = this.UseOverride
		        ulong local18 = 0

		        System.Int32 int32 = .Generate(local18, hashFromObjectIfNotNull, useOverride) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)

		        System.Int32 hashCode2 = .GetHashCode()
		        System.Boolean useFadeIn_Override = this.UseFadeIn_Override
		        hashFromObjectIfNotNull = hashCode2

		        System.Int32 int322 = .Generate(int32, hashFromObjectIfNotNull, useFadeIn_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int322

		        System.Int32 hashCode3 = .GetHashCode()
		        System.Boolean useFadeOut_Override = this.UseFadeOut_Override
		        hashFromObjectIfNotNull = hashCode3

		        System.Int32 int323 = .Generate(int32, hashFromObjectIfNotNull, useFadeOut_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int323

		        System.Int32 hashCode4 = .GetHashCode()
		        System.Boolean useWeight_Override = this.UseWeight_Override
		        hashFromObjectIfNotNull = hashCode4

		        System.Int32 int324 = .Generate(int32, hashFromObjectIfNotNull, useWeight_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int324

		        [instruction error - managed method being called is null]
		        System.Boolean useImportance_Override = this.UseImportance_Override
		        hashFromObjectIfNotNull = int324

		        System.Int32 int325 = .Generate(int32, hashFromObjectIfNotNull, useImportance_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int325

		        System.Int32 hashCode5 = .GetHashCode()
		        System.Boolean useDuration_Override = this.UseDuration_Override
		        hashFromObjectIfNotNull = hashCode5

		        System.Int32 int326 = .Generate(int32, hashFromObjectIfNotNull, useDuration_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        return int326
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectNodeOverride
	System.Void .ctor()

		base..ctor()
		return


