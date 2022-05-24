Type: BlueprintRequirement


	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDataComponent/BlueprintRequirement
	ProjectM.PrefabGUID get_ItemPrefabGuid()

		[instruction error - managed method being called is null]

		if ( != 0)
		    ProjectM.ItemDataComponent item = this.Item

		    ProjectM.PrefabGuidComponent component = item.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 guidHash = component.GuidHash
		    this._CachedPrefabGuid = guidHash
		endif
        
		return constant8
		throw new System.NullReferenceException()


