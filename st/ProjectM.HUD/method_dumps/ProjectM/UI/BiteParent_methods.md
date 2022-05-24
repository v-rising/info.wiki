Type: BiteParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteParent
	UnityEngine.RectTransform get_IconRect()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		    UnityEngine.UI.Image icon = this.Icon

		    UnityEngine.RectTransform component = icon.GetComponent<UnityEngine.RectTransform>()
		    this._IconRect = component
		    return component
		endif
        
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteParent
	System.Void OnPointerEnter()
		this.IsHovered = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteParent
	System.Void OnPointerExit()
		this.IsHovered = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteParent
	System.Void .ctor()

		base..ctor()
		return


