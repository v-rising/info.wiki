Type: <>c__DisplayClass54_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/<>c__DisplayClass54_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/<>c__DisplayClass54_0
	System.Void <TryFindBuildMenu>b__0(Unity.Entities.Entity entity, ProjectM.UI.BuildMenu menu)
		ulong local3 = 0

		LambdaForEachDescriptionConstructionMethods.ThrowCodeGenInvalidMethodCalledException()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/<>c__DisplayClass54_0
	System.Void <TryFindBuildMenu>b__1(System.Int32 itemIndex)
		ProjectM.UI.BuildMenuMapper <>4__this = this.<>4__this
		ProjectM.UI.BuildMenu _BuildMenu = <>4__this._BuildMenu
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_CategoryEntry,ProjectM.UI.BuildMenu_CategoryEntry/Data> buildingCategorySelectionGroup = _BuildMenu.BuildingCategorySelectionGroup

		System.Boolean boolean = buildingCategorySelectionGroup.TryGetEntry()

		if (boolean != False)
		    ProjectM.UI.BuildMenuMapper <>4__this2 = this.<>4__this
		      = local3.

		    <>4__this2.SetSelectedCategory(itemIndex) //(Int32 index)
		    ProjectM.UI.BuildMenuMapper <>4__this3 = this.<>4__this
		    ProjectM.UI.BuildMenu _BuildMenu2 = <>4__this3._BuildMenu
		    ProjectM.UISoundType categoryClickSound = _BuildMenu2.CategoryClickSound
		    ProjectM.UISoundMapping uiSoundMapping = _BuildMenu2.UiSoundMapping

		    ProjectM.Audio.UIAudio.Play(uiSoundMapping, categoryClickSound) //(UISoundMapping soundMapping, UISoundType soundType)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/<>c__DisplayClass54_0
	System.Void <TryFindBuildMenu>b__2(System.Int32 itemIndex)
		ProjectM.UI.BuildMenuMapper <>4__this = this.<>4__this
		ProjectM.UI.BuildMenu _BuildMenu = <>4__this._BuildMenu
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data> buildingTagSelectionGroup = _BuildMenu.BuildingTagSelectionGroup

		System.Boolean boolean = buildingTagSelectionGroup.TryGetEntry()

		if (boolean != False)
		    ProjectM.UI.BuildMenuMapper <>4__this2 = this.<>4__this
		      = local3.

		    <>4__this2.SetSelectedTag(itemIndex) //(Int32 index)
		    ProjectM.UI.BuildMenuMapper <>4__this3 = this.<>4__this
		    ProjectM.UI.BuildMenu _BuildMenu2 = <>4__this3._BuildMenu
		    ProjectM.UISoundType categoryClickSound = _BuildMenu2.CategoryClickSound
		    ProjectM.UISoundMapping uiSoundMapping = _BuildMenu2.UiSoundMapping

		    ProjectM.Audio.UIAudio.Play(uiSoundMapping, categoryClickSound) //(UISoundMapping soundMapping, UISoundType soundType)
		endif
        
		return
		throw new System.NullReferenceException()


