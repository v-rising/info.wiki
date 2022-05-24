Type: ErrorContextEntry


	Generated Pseudocode:

	Declaring Type: ErrorContextEntry
	System.Void RefreshData(ErrorContextEntry/Data data)
		LocalizedText errorText = this.ErrorText

		errorText.ForceSet()

		UnityEngine.GameObject gameObject = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ErrorContextEntry
	System.Void .ctor()

		base..ctor()
		return


