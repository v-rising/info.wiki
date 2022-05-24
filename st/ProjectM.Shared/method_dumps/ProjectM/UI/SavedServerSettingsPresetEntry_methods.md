Type: SavedServerSettingsPresetEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	ProjectM.ServerGameSettings get_Settings()
		ProjectM.ServerGameSettings _Settings = this._Settings
		return _Settings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.String get_Hash()
		System.String _Hash = this._Hash
		return _Hash



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.String get_Name()
		System.String _Name = this._Name
		return _Name



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.String get_Description()
		System.String _Description = this._Description
		return _Description



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.String get_FullFilePath()
		System.String _FullFilePath = this._FullFilePath
		return _FullFilePath



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.Void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)

		if (constant1 == 0)
		endif
        
		ProjectM.UISoundType clickSoundType = this.ClickSoundType
		ProjectM.UISoundMapping soundMapping = this.SoundMapping
		System.Boolean local4 = this._Selected == False
		this._Selected = local4

		ProjectM.Audio.UIAudio.Play(soundMapping, clickSoundType) //(UISoundMapping soundMapping, UISoundType soundType)
		System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry> onSelected = this.OnSelected

		if (onSelected == 0)
            goto INSN_181531FC6
        endif
		ulong local7 = 0

		onSelected.Invoke(local7) //(T obj)
		return

		INSN_181531FC6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		this._Hovered = True
		UnityEngine.UI.Image background = this.Background
		UnityEngine.Sprite backgroundSelected = this.BackgroundSelected

		background.sprite = backgroundSelected
		ProjectM.UISoundType hoverSoundType = this.HoverSoundType
		ProjectM.UISoundMapping soundMapping = this.SoundMapping

		ProjectM.Audio.UIAudio.Play(soundMapping, hoverSoundType) //(UISoundMapping soundMapping, UISoundType soundType)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		this._Hovered = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.Void Update()
		UnityEngine.UI.Image background = this.Background

		if (this._Selected != False)
		else
		    UnityEngine.Sprite backgroundNormal = this.BackgroundNormal
		endif
        

		background.sprite = backgroundNormal
		UnityEngine.UI.Image background2 = this.Background

		if (this._Hovered == False)
            goto INSN_181532194
        endif

		INSN_181532194:
		UnityEngine.Color colorNormal = this.ColorNormal

		background2.color = colorNormal
		ProjectM.UI.SimpleStunButton deleteButton = this.DeleteButton

		UnityEngine.GameObject gameObject = deleteButton.gameObject

		if (this._Type == 1)
            goto INSN_1815321D9
        endif

		INSN_1815321D9:
		System.Boolean _Selected = this._Selected
		System.Boolean local13 = _Selected != False

		StunShared.UI.UIHelper.SetActive(gameObject, local13) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton officialButton = this.OfficialButton

		UnityEngine.GameObject gameObject2 = officialButton.gameObject
		System.Boolean local18 = this._Type == 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local18) //(GameObject gameObject, Boolean isActive)
		TMPro.TMP_Text timestampText = this.TimestampText

		UnityEngine.GameObject gameObject3 = timestampText.gameObject
		System.Boolean local23 = this._Type == 1

		StunShared.UI.UIHelper.SetActive(gameObject3, local23) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.Void Init(System.String fullFilePath, ProjectM.ServerGameSettingsTemplate template, ProjectM.UI.ServerSettingsPresetType presetType)
		System.Int32 local4 = presetType.value__
		ulong local5 = 0
		this._FullFilePath = fullFilePath
		System.String name = template.Name

		System.String localizedStringOrDefault = StunShared.UI.UIHelper.GetLocalizedStringOrDefault(name) //(String keyOrText)
		System.String description = template.Description

		System.String localizedStringOrDefault2 = StunShared.UI.UIHelper.GetLocalizedStringOrDefault(description) //(String keyOrText)
		this._Name = localizedStringOrDefault
		this._Description = localizedStringOrDefault2
		ProjectM.ServerGameSettings settings = template.Settings
		this._Settings = settings
		ProjectM.ServerGameSettings _Settings = this._Settings

		System.String string = _Settings.FullJsonHash(local5) //(String& jsonString)
		this._Hash = string
		TMPro.TMP_Text nameText = this.NameText
		this._Type = local4
		this._Selected = False
		System.String _Name = this._Name

		nameText.text = _Name
		System.String _FullFilePath = this._FullFilePath

		System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>(_FullFilePath) //(IEnumerable`1 source)

		if (isNullOrEmpty == False)
		    System.String _FullFilePath2 = this._FullFilePath

		    System.DateTime lastWriteTime = System.IO.File.GetLastWriteTime(_FullFilePath2) //(String path)
		    TMPro.TMP_Text timestampText = this.TimestampText

		    System.String string2 = .ToString("yyyy-MM-dd HH:mm:ss") //(String format)

		    timestampText.text = string2
		endif
        
		TMPro.TMP_Text timestampText2 = this.TimestampText

		UnityEngine.GameObject gameObject = timestampText2.gameObject
		System.String _FullFilePath3 = this._FullFilePath

		System.Boolean isNullOrEmpty2 = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>(_FullFilePath3) //(IEnumerable`1 source)
		System.Boolean local31 = isNullOrEmpty2 == False

		StunShared.UI.UIHelper.SetActive(gameObject, local31) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.ServerSettingsPresetType _Type = this._Type

		if (_Type == 0)
            goto INSN_181531ED7
        endif

		if (_Type != 1)
            goto INSN_181531ED7
        endif
		ProjectM.UI.SimpleStunButton deleteButton = this.DeleteButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = deleteButton.m_OnClick

		m_OnClick.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton deleteButton2 = this.DeleteButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = deleteButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'OnClick_DeleteButton' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction) //(UnityAction call)

		INSN_181531ED7:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.Void OnClick_DeleteButton()
		System.Action`1<ProjectM.UI.SavedServerSettingsPresetEntry> onDeleteClicked = this.OnDeleteClicked

		if (onDeleteClicked != 0)

		    onDeleteClicked.Invoke(this) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.Boolean TryDeletePreset()
		System.String _FullFilePath = this._FullFilePath

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_FullFilePath) //(String value)

		if (isNullOrEmpty == False)
		    System.String _FullFilePath2 = this._FullFilePath

		    System.Boolean boolean = _FullFilePath2.EndsWith(".json") //(String value)

		    if (boolean != False)
		        System.String _FullFilePath3 = this._FullFilePath

		        System.IO.File.Delete(_FullFilePath3) //(String path)
		        return True

		        System.String string = System.String.Concat()

		        UnityEngine.Debug.LogError(string) //(Object message)

		        UnityEngine.Debug.LogException()
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.Void Deselect()
		this._Selected = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SavedServerSettingsPresetEntry
	System.Void .ctor()

		base..ctor()
		return


