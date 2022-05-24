Type: MenuButton


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Boolean get_Interactable()
		System.Boolean _Interactable = this._Interactable
		return _Interactable



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Boolean get_ForceHilight()
		System.Boolean _ForceHilight = this._ForceHilight
		return _ForceHilight



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()

		UnityEngine.RectTransform component = base.GetComponent<UnityEngine.RectTransform>()
		this._RectTransform = component



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void Initialize(StunLocalization.LocalizationKey localizationKey, UnityEngine.UI.Button/ButtonClickedEvent onClick, System.Boolean interactable, System.Boolean forceHilight)
		this._Interactable = interactable
		this.LocalizationKey = constant1
		this._ForceHilight = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void Initialize(System.String text, UnityEngine.Events.UnityAction onClick)
		TMPro.TextMeshProUGUI buttonText = this.ButtonText

		System.Single flexibleWidth = buttonText.flexibleWidth
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void Initialize(ProjectM.UI.MenuButtonData menuButton)
		ProjectM.UI.MenuEntryType entryType = menuButton.EntryType
		this._EntryType = entryType
		UnityEngine.RectTransform _RectTransform = this._RectTransform

		UnityEngine.Vector2 sizeDelta = _RectTransform.sizeDelta
		ProjectM.UI.MenuButtonSettings settings = menuButton.Settings
		UnityEngine.RectTransform _RectTransform2 = this._RectTransform
		System.Single buttonHeight = settings.ButtonHeight

		_RectTransform2.sizeDelta = sizeDelta
		ProjectM.UI.MenuEntryType entryType2 = menuButton.EntryType

		if (entryType2 == 0)
		    UnityEngine.UI.Image dividerImage = this.DividerImage

		    UnityEngine.GameObject gameObject = dividerImage.gameObject
		    ulong local15 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local15) //(GameObject gameObject, Boolean isActive)
		    TMPro.TextMeshProUGUI buttonText = this.ButtonText

		    UnityEngine.GameObject gameObject2 = buttonText.gameObject
		    System.Int64 local20 = 1

		    StunShared.UI.UIHelper.SetActive(gameObject2, local20) //(GameObject gameObject, Boolean isActive)
		    StunLocalization.LocalizationKey localizationKey = menuButton.LocalizationKey
		    ProjectM.UI.SimpleStunButton stunButton = this.StunButton
		    this.LocalizationKey = localizationKey
		    System.Boolean interactable = menuButton.Interactable
		    this._Interactable = interactable
		    System.Boolean forceHilight = menuButton.ForceHilight
		    this._ForceHilight = forceHilight
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent onClick = menuButton.OnClick
		    stunButton.m_OnClick = onClick
		    ProjectM.UI.MenuButtonSettings settings2 = menuButton.Settings
		    TMPro.TextMeshProUGUI buttonText2 = this.ButtonText
		    System.Single textSize = settings2.TextSize

		    buttonText2.fontSizeMax = textSize
		    ProjectM.UI.MenuButtonSettings settings3 = menuButton.Settings
		    TMPro.TMP_FontAsset fontStandard = settings3.FontStandard
		    this._FontStandard = fontStandard
		    ProjectM.UI.MenuButtonSettings settings4 = menuButton.Settings
		    TMPro.TMP_FontAsset fontHover = settings4.FontHover
		    this._FontHover = fontHover
		    TMPro.TextMeshProUGUI buttonText3 = this.ButtonText
		    TMPro.TMP_FontAsset _FontStandard = this._FontStandard

		    buttonText3.font = _FontStandard
		    return
		endif
        

		if (entryType2 == 1)
		    TMPro.TextMeshProUGUI buttonText4 = this.ButtonText
		    this._Interactable = False

		    UnityEngine.GameObject gameObject3 = buttonText4.gameObject
		    ulong local41 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject3, local41) //(GameObject gameObject, Boolean isActive)
		    UnityEngine.UI.Image dividerImage2 = this.DividerImage

		    UnityEngine.GameObject gameObject4 = dividerImage2.gameObject
		    System.Int64 local46 = 1

		    StunShared.UI.UIHelper.SetActive(gameObject4, local46) //(GameObject gameObject, Boolean isActive)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void Select()
		ProjectM.UI.SimpleStunButton stunButton = this.StunButton

		MagicaCloth.Define/Error error = stunButton.VerifyData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void OnDeselect(UnityEngine.EventSystems.BaseEventData eventData)
		this._Selected = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		ProjectM.UI.SimpleStunButton stunButton = this.StunButton

		if ( != 0)
		    TMPro.TextMeshProUGUI buttonText = this.ButtonText
		    this._Selected = True
		    TMPro.TMP_FontAsset _FontHover = this._FontHover

		    buttonText.font = _FontHover
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		TMPro.TextMeshProUGUI buttonText = this.ButtonText
		this._Selected = False
		TMPro.TMP_FontAsset _FontStandard = this._FontStandard

		buttonText.font = _FontStandard
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void OnSelect(UnityEngine.EventSystems.BaseEventData eventData)
		this._Selected = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void Update()

		if (this._EntryType == 0)
		    StunLocalization.LocalizationKey localizationKey = this.LocalizationKey
		    TMPro.TextMeshProUGUI buttonText = this.ButtonText

		    System.String string = StunLocalization.Localization.Get()

		    buttonText.text = string
		    System.Boolean _Selected = this._Selected
		    UnityEngine.GameObject[] selectedGameObjects = this.SelectedGameObjects

		    StunShared.UI.UIHelper.SetActive(selectedGameObjects, _Selected) //(GameObject[] gameObjects, Boolean isActive)
		endif
        
		ProjectM.UI.SimpleStunButton stunButton = this.StunButton
		System.Boolean _Interactable = this._Interactable

		stunButton.interactable = _Interactable
		ProjectM.UI.SimpleStunButton stunButton2 = this.StunButton
		System.Boolean _ForceHilight = this._ForceHilight

		stunButton2.ForceHilight = _ForceHilight
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuButton
	System.Void .ctor()

		base..ctor()
		return


