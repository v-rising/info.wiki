Type: RequirementEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RequirementEntry
	static System.Void RefreshData(ProjectM.UI.RequirementEntry entry, ProjectM.UI.RequirementEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data> parent)
		UnityEngine.UI.Image icon = entry.Icon
		  = data.

		icon.set_sprite()
		LocalizedText amount = entry.Amount

		System.String string = .ToString()

		System.String string2 = .ToString()

		System.String string3 = System.String.Concat(string, "/", string2) //(String str0, String str1, String str2)

		amount.ForceSet(string3) //(String text)
		LocalizedText name = entry.Name
		  = data.

		name.Set()
		TMPro.TMP_Text amountText = entry.AmountText

		if ( < string3)

		    amountText.set_color()
		    TMPro.TMP_Text nameText = entry.NameText
		else

		    amountText.set_color()
		    TMPro.TMP_Text nameText2 = entry.NameText
		endif
        

		nameText2.set_color()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RequirementEntry
	System.Void .ctor()

		base..ctor()
		return


