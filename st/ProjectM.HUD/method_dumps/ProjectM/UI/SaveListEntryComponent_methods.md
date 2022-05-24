Type: SaveListEntryComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SaveListEntryComponent
	System.Void Awake()

		Stunlock.Fmod.FmodEventGuid fmodEventGuid = .ToFmodEventGuid()
		this._SelectSound = constant5

		Stunlock.Fmod.FmodEventGuid fmodEventGuid2 = .ToFmodEventGuid()
		this._DeselectSound = constant6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SaveListEntryComponent
	System.Void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action`2<System.Boolean,System.Int32> onClick = this.OnClick
		System.Boolean local3 = this._Selected == False
		this._Selected = local3

		if (onClick != 0)
		    System.Int32 entryIndex = this.EntryIndex

		    onClick.Invoke(local3, entryIndex) //(T1 arg1, T2 arg2)
		endif
        

		if (local3 == False)
            goto INSN_180F299F8
        endif

		INSN_180F299F8:
		Stunlock.Fmod.FmodEventGuid _DeselectSound = this._DeselectSound

		ProjectM.Audio.UIAudio.Play(_DeselectSound) //(FmodEventGuid fmodGuid)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SaveListEntryComponent
	System.Void SetData(System.String name, System.String description, System.DateTime dateTime, System.Boolean selected, System.Action`2<System.Boolean,System.Int32> onClick)
		System.DateTime _CachedDateTime = this._CachedDateTime

		System.Boolean boolean = System.DateTime.op_Inequality()

		if (boolean != False)

		    System.String string = .ToString("yyyy-MM-dd HH:mm:ss") //(String format)
		    this._CacheddDateTimeString = string
		endif
        
		TMPro.TMP_Text name = this.Name

		name.text = name
		TMPro.TMP_Text description = this.Description

		description.text = description
		TMPro.TMP_Text dateTime = this.DateTime
		System.String _CacheddDateTimeString = this._CacheddDateTimeString

		dateTime.text = _CacheddDateTimeString
		this._Selected = 0
		this._CachedDateTime = 0
		this._Name = name
		this.OnClick = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SaveListEntryComponent
	System.Void Update()
		UnityEngine.UI.Image selected = this.Selected

		UnityEngine.GameObject gameObject = selected.gameObject
		System.Boolean _Selected = this._Selected

		StunShared.UI.UIHelper.SetActive(gameObject, _Selected) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SaveListEntryComponent
	System.Void .ctor()

		base..ctor()
		return


