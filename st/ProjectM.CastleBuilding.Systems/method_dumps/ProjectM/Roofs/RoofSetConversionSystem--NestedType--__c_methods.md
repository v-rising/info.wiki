Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofSetConversionSystem/<>c
	static System.Void .cctor()
		ProjectM.Roofs.RoofSetConversionSystem/<>c enumeratorInstance = new ProjectM.Roofs.RoofSetConversionSystem/<>c()

		enumeratorInstance..ctor()
		ProjectM.Roofs.RoofSetConversionSystem/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofSetConversionSystem/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofSetConversionSystem/<>c
	System.Int32 <OnUpdate>b__0_2(ProjectM.Roofs.RoofTileAuthoring a, ProjectM.Roofs.RoofTileAuthoring b)
		ulong local3 = 0
		ProjectM.Roofs.TileBlobRootType tileBlobType = a.TileBlobType
		ProjectM.Roofs.TileBlobRootType tileBlobType2 = b.TileBlobType

		if (tileBlobType == tileBlobType2)

		    ProjectM.PrefabGuidComponent component = a.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 guidHash = component.GuidHash

		    ProjectM.PrefabGuidComponent component2 = b.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 guidHash2 = component2.GuidHash

		    System.Int32 int32 = .CompareTo(guidHash2) //(Int32 value)
		    return int32
		endif
        

		System.Int32 int322 = .CompareTo()
		return int322
		throw new System.NullReferenceException()


