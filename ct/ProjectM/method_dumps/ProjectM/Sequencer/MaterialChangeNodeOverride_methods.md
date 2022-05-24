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

		if (constant1 == 0)
		endif
        
		ulong local2 = 0

		if (this.Material == local2)
            goto INSN_182EFE791
        endif

		if ( == local2)
            goto INSN_182EFE791
        endif
		System.String gUID = this.GUID

		[instruction error - managed method being called is null]

		if ( == 0)
            goto INSN_182EFE791
        endif

		System.String string = System.String.Format("{0} has missing override GUID, has this asset not been patched? Try manually patching this asset!", sourceAsset) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string, sourceAsset) //(Object message, Object context)
		ulong local8 = 0
		return local8

		INSN_182EFE791:

		System.Type type = string.GetType()

		System.String fullName = type.FullName

		System.Int32 hashCode = fullName.GetHashCode()

		..ctor(hashCode) //(Int32 seed)
		  = string.

		[instruction error - managed method being called is null]
		  = string.

		System.Int32 int32 = .Generate()
		  = string.

		[instruction error - managed method being called is null]
		  = string.

		System.Int32 int322 = .Generate()
		int32 = int322

		[instruction error - managed method being called is null]
		  = string.
		int32 = int322

		System.Int32 int323 = .Generate()
		int32 = int323

		System.Int32 hashCode2 = .GetHashCode()
		  = string.
		int32 = hashCode2

		System.Int32 int324 = .Generate()
		int32 = int324

		System.Int32 hashCode3 = .GetHashCode()
		  = string.
		int32 = hashCode3

		System.Int32 int325 = .Generate()
		int32 = int325

		System.Int32 hashCode4 = .GetHashCode()
		  = string.
		int32 = hashCode4

		System.Int32 int326 = .Generate()
		int32 = int326

		[instruction error - managed method being called is null]
		  = string.
		int32 = int326

		System.Int32 int327 = .Generate()
		int32 = int327

		System.Int32 hashCode5 = .GetHashCode()
		  = string.
		int32 = hashCode5

		System.Int32 int328 = .Generate()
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


