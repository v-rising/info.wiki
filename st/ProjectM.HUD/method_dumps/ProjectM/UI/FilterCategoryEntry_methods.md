Type: FilterCategoryEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FilterCategoryEntry
	static System.Void RefreshData(ProjectM.UI.FilterCategoryEntry entry, ProjectM.UI.FilterCategoryEntry/Data data, ProjectM.ControllerType controllerType)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(entry, local4) //(Object x, Object y)

		if (boolean != False)
		    LocalizedText textName = entry.TextName
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(textName, local8) //(Object x, Object y)

		    if (boolean2 != False)
		        LocalizedText textName2 = entry.TextName

		        if (constant18 == 0)

		            if (constant20 == 0)

		                if (constant22 == constant20)
		                else
		                else
		                else
		                    UnityEngine.Color color_Disabled = entry.Color_Disabled
		                endif
                        

		                textName2.SetColor(color_Disabled) //(Color color)
		            endif
                    
		            UnityEngine.UI.Image imageSelect = entry.ImageSelect

		            UnityEngine.GameObject gameObject = imageSelect.gameObject

		            StunShared.UI.UIHelper.SetActive()
		            LocalizedText textName3 = entry.TextName

		            textName3.Set()
		            entry.Stacks = 0
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FilterCategoryEntry
	System.Void .ctor()

		base..ctor()
		return


