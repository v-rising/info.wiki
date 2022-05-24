Type: Focusable


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Focusable
	System.Void SetFocused(System.Boolean focus, ProjectM.UI.Focusable/Direction direction)
		this.HasFocus = focus
		System.Int32 local3 = direction.value__

		if (focus != False)

		    [instruction error - managed method being called is null]
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Focusable
	System.Void OnFocused(ProjectM.UI.Focusable/Direction direction)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Focusable
	System.Void .ctor()
		ulong local1 = 0

		this.OnFocused(local1) //(Direction direction)
		return


