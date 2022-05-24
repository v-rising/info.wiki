Type: BuildMenuCategoryAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuCategoryAsset
	ProjectM.UI.BuildMenuCategoryAsset/Tag get_PreviousTag()
		ProjectM.UI.BuildMenuCategoryAsset/Tag _PreviousTag = this._PreviousTag

		if (_PreviousTag == 0)
		    ProjectM.UI.BuildMenuCategoryAsset/Tag[] tags = this.Tags
		    ProjectM.UI.BuildMenuCategoryAsset/Tag local3 = tags[0]
		endif
        
		return _PreviousTag
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuCategoryAsset
	System.Void set_PreviousTag(ProjectM.UI.BuildMenuCategoryAsset/Tag value)
		this._PreviousTag = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuCategoryAsset
	System.Void .ctor()

		base..ctor()
		return


