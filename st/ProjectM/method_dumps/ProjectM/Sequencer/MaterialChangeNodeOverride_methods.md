Type: MaterialChangeNodeOverride


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeNodeOverride
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeNodeOverride
	System.Void AddGameObjectReferences(System.Collections.Generic.List`1<UnityEngine.GameObject> references)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeNodeOverride
	static ProjectM.Sequencer.MaterialChangeNodeOverride CreateNew(System.String nodeGuid)
		ProjectM.Sequencer.MaterialChangeNodeOverride materialChangeNodeOverride = new ProjectM.Sequencer.MaterialChangeNodeOverride()

		materialChangeNodeOverride..ctor()
		materialChangeNodeOverride.NodeGuid = nodeGuid
		materialChangeNodeOverride.UseOverride = False

		materialChangeNodeOverride.SetCurrentVersion()
		return materialChangeNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeNodeOverride
	System.Int32 GetDeterministicHash(UnityEngine.Object sourceAsset)
		ulong local2 = 0

		if (this.Material != local2)

		    if ( != local2)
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
		        ProjectM.RendererTagMask renderMaskTagOverride = this.RenderMaskTagOverride

		        System.Int32 hashFromObjectIfNotNull2 = base.GetHashFromObjectIfNotNull(renderMaskTagOverride) //(Object obj)
		        System.Boolean use_RenderMaskTagOverride = this.Use_RenderMaskTagOverride

		        System.Int32 int322 = .Generate(int32, hashFromObjectIfNotNull2, use_RenderMaskTagOverride) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int322

		        [instruction error - managed method being called is null]
		        System.Boolean use_ImportanceOverride = this.Use_ImportanceOverride
		        hashFromObjectIfNotNull2 = int322

		        System.Int32 int323 = .Generate(int32, hashFromObjectIfNotNull2, use_ImportanceOverride) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int323

		        System.Int32 hashCode2 = .GetHashCode()
		        System.Boolean use_AdditionalMaterialOverride = this.Use_AdditionalMaterialOverride
		        hashFromObjectIfNotNull2 = hashCode2

		        System.Int32 int324 = .Generate(int32, hashFromObjectIfNotNull2, use_AdditionalMaterialOverride) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int324

		        System.Int32 hashCode3 = .GetHashCode()
		        System.Boolean use_CopyNormalMapOverride = this.Use_CopyNormalMapOverride
		        hashFromObjectIfNotNull2 = hashCode3

		        System.Int32 int325 = .Generate(int32, hashFromObjectIfNotNull2, use_CopyNormalMapOverride) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int325

		        System.Int32 hashCode4 = .GetHashCode()
		        System.Boolean use_CopyBaseMapOverride = this.Use_CopyBaseMapOverride
		        hashFromObjectIfNotNull2 = hashCode4

		        System.Int32 int326 = .Generate(int32, hashFromObjectIfNotNull2, use_CopyBaseMapOverride) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int326

		        [instruction error - managed method being called is null]
		        System.Boolean use_ShadowCastingModeOverride = this.Use_ShadowCastingModeOverride
		        hashFromObjectIfNotNull2 = int326

		        System.Int32 int327 = .Generate(int32, hashFromObjectIfNotNull2, use_ShadowCastingModeOverride) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int327

		        System.Int32 hashCode5 = .GetHashCode()
		        System.Boolean useDuration_Override = this.UseDuration_Override
		        hashFromObjectIfNotNull2 = hashCode5

		        System.Int32 int328 = .Generate(int32, hashFromObjectIfNotNull2, useDuration_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        return int328
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeNodeOverride
	static ProjectM.Sequencer.MaterialChangeNodeOverride CreateDefault()
		System.String empty = System.String.Empty
		ProjectM.Sequencer.MaterialChangeNodeOverride materialChangeNodeOverride = new ProjectM.Sequencer.MaterialChangeNodeOverride()

		materialChangeNodeOverride..ctor()
		materialChangeNodeOverride.NodeGuid = empty
		materialChangeNodeOverride.UseOverride = False

		materialChangeNodeOverride.SetCurrentVersion()
		return materialChangeNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeNodeOverride
	System.Void .ctor()

		base..ctor()
		return


