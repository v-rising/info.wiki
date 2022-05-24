Type: ScreenShakeNodeOverride


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ScreenShakeNodeOverride
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ScreenShakeNodeOverride
	System.Void AddGameObjectReferences(System.Collections.Generic.List`1<UnityEngine.GameObject> references)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ScreenShakeNodeOverride
	static ProjectM.Sequencer.ScreenShakeNodeOverride CreateNew(System.String nodeGuid)
		ProjectM.Sequencer.ScreenShakeNodeOverride screenShakeNodeOverride = new ProjectM.Sequencer.ScreenShakeNodeOverride()

		screenShakeNodeOverride..ctor()
		screenShakeNodeOverride.NodeGuid = nodeGuid
		screenShakeNodeOverride.UseOverride = False
		screenShakeNodeOverride.UseMinRange_Override = False
		screenShakeNodeOverride.MinRange_Override = 1
		screenShakeNodeOverride.UseMaxRange_Override = False
		screenShakeNodeOverride.MaxRange_Override = 2
		screenShakeNodeOverride.UseForce_Override = False
		screenShakeNodeOverride.Force_Override = 0.2
		screenShakeNodeOverride.UseSideForce_Override = False
		screenShakeNodeOverride.SideForce_Override = 0.2

		screenShakeNodeOverride.SetCurrentVersion()
		return screenShakeNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ScreenShakeNodeOverride
	static ProjectM.Sequencer.ScreenShakeNodeOverride CreateDefault()
		System.String empty = System.String.Empty
		ProjectM.Sequencer.ScreenShakeNodeOverride screenShakeNodeOverride = new ProjectM.Sequencer.ScreenShakeNodeOverride()

		screenShakeNodeOverride..ctor()
		screenShakeNodeOverride.NodeGuid = empty
		screenShakeNodeOverride.UseOverride = False
		screenShakeNodeOverride.UseMinRange_Override = False
		screenShakeNodeOverride.MinRange_Override = 1
		screenShakeNodeOverride.UseMaxRange_Override = False
		screenShakeNodeOverride.MaxRange_Override = 2
		screenShakeNodeOverride.UseForce_Override = False
		screenShakeNodeOverride.Force_Override = 0.2
		screenShakeNodeOverride.UseSideForce_Override = False
		screenShakeNodeOverride.SideForce_Override = 0.2

		screenShakeNodeOverride.SetCurrentVersion()
		return screenShakeNodeOverride
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ScreenShakeNodeOverride
	System.Int32 GetDeterministicHash(UnityEngine.Object sourceAsset)
		ulong local2 = 0

		if ( != local2)

		    if (this.ScreenShakeComponent != local2)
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
		        System.Boolean useForce_Override = this.UseForce_Override
		        hashFromObjectIfNotNull = hashCode2

		        System.Int32 int322 = .Generate(int32, hashFromObjectIfNotNull, useForce_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int322

		        System.Int32 hashCode3 = .GetHashCode()
		        System.Boolean useSideForce_Override = this.UseSideForce_Override
		        hashFromObjectIfNotNull = hashCode3

		        System.Int32 int323 = .Generate(int32, hashFromObjectIfNotNull, useSideForce_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int323

		        System.Int32 hashCode4 = .GetHashCode()
		        System.Boolean useMaxRange_Override = this.UseMaxRange_Override
		        hashFromObjectIfNotNull = hashCode4

		        System.Int32 int324 = .Generate(int32, hashFromObjectIfNotNull, useMaxRange_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int324

		        System.Int32 hashCode5 = .GetHashCode()
		        System.Boolean useMinRange_Override = this.UseMinRange_Override
		        hashFromObjectIfNotNull = hashCode5

		        System.Int32 int325 = .Generate(int32, hashFromObjectIfNotNull, useMinRange_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        int32 = int325

		        System.Int32 hashCode6 = .GetHashCode()
		        System.Boolean useDuration_Override = this.UseDuration_Override
		        hashFromObjectIfNotNull = hashCode6

		        System.Int32 int326 = .Generate(int32, hashFromObjectIfNotNull, useDuration_Override) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		        return int326
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ScreenShakeNodeOverride
	System.Void .ctor()

		base..ctor()
		return


