Type: SimplePopup


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopup
	System.Single get_BackgroundAlpha()
		UnityEngine.UI.Image backgroundFade = this.BackgroundFade

		UnityEngine.Color color = .color
		System.Single single = color.a
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopup
	System.Void set_BackgroundAlpha(System.Single value)
		UnityEngine.UI.Image backgroundFade = this.BackgroundFade

		UnityEngine.Color color = .color
		UnityEngine.UI.Image backgroundFade2 = this.BackgroundFade

		backgroundFade2.set_color()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopup
	System.Void Awake()
		ProjectM.UI.SimpleStunButton button = this.Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = button.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'OnButtonClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopup
	System.Void OnButtonClick()
		System.Action buttonClickAction = this.ButtonClickAction

		if (buttonClickAction != 0)

		    buttonClickAction.Invoke()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopup
	System.Void Show(StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey buttonKey, System.Boolean show)

		UnityEngine.GameObject gameObject = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, show) //(GameObject gameObject, Boolean isActive)

		if (show != False)
		    LocalizedText popupText = this.PopupText

		    popupText.Set()
		    LocalizedText buttonText = this.ButtonText

		    buttonText.Set()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopup
	System.Void Show(StunLocalization.LocalizedString localizedString, StunLocalization.LocalizationKey buttonKey, System.Boolean show)

		UnityEngine.GameObject gameObject = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, show) //(GameObject gameObject, Boolean isActive)

		if (show != False)
		    LocalizedText popupText = this.PopupText
		    ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		    popupText.Set()
		    LocalizedText buttonText = this.ButtonText

		    buttonText.Set()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopup
	System.Void Hide()

		UnityEngine.GameObject gameObject = base.gameObject
		ulong local4 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local4) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimplePopup
	System.Void .ctor()

		base..ctor()
		return


