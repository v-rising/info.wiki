Type: Structure


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuCategoryAsset/Structure
	ProjectM.PrefabGUID get_PrefabGuid()

		[instruction error - managed method being called is null]

		if ( != 0)
		    ProjectM.BlueprintDataComponent blueprint = this.Blueprint

		    ProjectM.PrefabGuidComponent component = blueprint.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 guidHash = component.GuidHash
		    this._PrefabGuid = guidHash
		endif
        
		ProjectM.PrefabGUID _PrefabGuid = this._PrefabGuid
		return _PrefabGuid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuCategoryAsset/Structure
	System.Void .ctor()

		base..ctor()
		return


