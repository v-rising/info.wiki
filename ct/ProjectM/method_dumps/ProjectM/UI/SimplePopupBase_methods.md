Type: SimplePopupBase


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopupBase
	System.Boolean get_IsOpen()

		UnityEngine.GameObject gameObject = base.gameObject

		System.Boolean activeSelf = gameObject.activeSelf
		return activeSelf
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopupBase
	ProjectM.UI.SimplePopupBase Show()

		UnityEngine.GameObject gameObject = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)

		this.OnShow()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopupBase
	System.Void Close()

		UnityEngine.GameObject gameObject = base.gameObject
		ulong local4 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local4) //(GameObject gameObject, Boolean isActive)

		this.OnShow()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopupBase
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopupBase
	System.Void OnClose()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopupBase
	System.Void .ctor()

		base..ctor()
		return


