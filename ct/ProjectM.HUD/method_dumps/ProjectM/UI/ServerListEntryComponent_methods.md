Type: ServerListEntryComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Boolean get_Selected()
		System.Boolean _Selected = this._Selected
		return _Selected



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Void set_Selected(System.Boolean value)
		this._Selected = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	ProjectM.Network.ServerDiscoveryData get_ServerData()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)

		if (this._IsFull == False)

		    if (this._VersionMismatch == False)
		        this._Hover = True
		        return
		    endif
            
		    this._Hover = False
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		this._Hover = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Void OnSelect(UnityEngine.EventSystems.BaseEventData eventData)

		UnityEngine.Debug.Log("On Select") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Void OnDeselect(UnityEngine.EventSystems.BaseEventData eventData)

		UnityEngine.Debug.Log("On Deselect") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)

		if (this._IsFull == False)

		    if (this._VersionMismatch == False)
		        System.Action`2<ProjectM.UI.ServerListEntryComponent,System.Int32> onEntrySelected = this.OnEntrySelected

		        if (onEntrySelected != 0)
		            System.Int32 _EntryIndex = this._EntryIndex

		            onEntrySelected.Invoke(this, _EntryIndex) //(T1 arg1, T2 arg2)
		            return
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Void SetData(System.Int32 index, ProjectM.UI.ServerListDataEntry server)
		UnityEngine.UI.Image background = this.Background
		this._EntryIndex = index
		UnityEngine.Color[] lineColors = this.LineColors
		index += 2
		index += index

		background.set_color()
		TMPro.TMP_Text serverNameText = this.ServerNameText
		System.String name = server.Name

		serverNameText.text = name
		this._Selected = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Void SetData(System.Int32 index, ProjectM.Network.ServerDiscoveryData serverData, System.Int32 gameVersion)
		this._EntryIndex = index
		this._IsFull = "v{0}"
		System.Boolean local11 =  != gameVersion
		this._VersionMismatch = local11
		UnityEngine.Color[] lineColors = this.LineColors
		UnityEngine.UI.Image background = this.Background
		this._HasCharacter = local11
		System.Boolean local14 = serverData.HasData
		local14 += local14

		background.set_color()
		TMPro.TMP_Text serverNameText = this.ServerNameText

		if (background == 0)

		    System.String string = .GetString()

		    serverNameText.text = string
		    TMPro.TMP_Text playersText = this.PlayersText

		    System.String string2 = .GetString()

		    playersText.text = string2
		    TMPro.TMP_Text totalPlayersText = this.TotalPlayersText

		    System.String string3 = .GetString()

		    totalPlayersText.text = string3
		    TMPro.TMP_Text latencyText = this.LatencyText
		    System.Single local31 =  * 1000

		    System.String string4 = .GetString()

		    latencyText.text = string4
		    TMPro.TMP_Text dayText = this.DayText

		    System.String string5 = .GetString()

		    dayText.text = string5
		    TMPro.TMP_Text versionText = this.VersionText

		    System.String string6 = .GetString()

		    System.String id = versionText.id
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Void Update()
		System.Boolean _Hover = this._Hover
		UnityEngine.GameObject[] hoveredGameObjects = this.HoveredGameObjects

		StunShared.UI.UIHelper.SetActive(hoveredGameObjects, _Hover) //(GameObject[] gameObjects, Boolean isActive)
		UnityEngine.GameObject[] unhoveredGameObjects = this.UnhoveredGameObjects
		System.Boolean local5 = this._Hover == False

		StunShared.UI.UIHelper.SetActive(unhoveredGameObjects, local5) //(GameObject[] gameObjects, Boolean isActive)
		System.Boolean _Selected = this._Selected
		UnityEngine.GameObject[] selectedGameObjects = this.SelectedGameObjects

		StunShared.UI.UIHelper.SetActive(selectedGameObjects, _Selected) //(GameObject[] gameObjects, Boolean isActive)
		UnityEngine.GameObject[] deSelectedGameObjects = this.DeSelectedGameObjects
		System.Boolean local11 = this._Selected == False

		StunShared.UI.UIHelper.SetActive(deSelectedGameObjects, local11) //(GameObject[] gameObjects, Boolean isActive)
		TMPro.TMP_Text latencyText = this.LatencyText

		UnityEngine.GameObject gameObject = latencyText.gameObject
		ulong local17 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local17) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Graphic[] targets = this.Targets
		ulong local19 = 0
		System.Int32 length = targets.Length

		if (local19 < length)
		    UnityEngine.UI.Graphic graphic = targets[local19]

		    if (this._IsFull == False)

		        if (this._VersionMismatch == False)

		            if (this._Selected == False)

		                if (this._Hover == False)
		                else
		                    UnityEngine.Color hoverTargetColor = this.HoverTargetColor

		                    graphic.color = hoverTargetColor

		                    if (constant14 == 0)
                                goto INSN_182387F85
                            endif
		                    TMPro.TMP_FontAsset hoveredFont = this.HoveredFont

		                    .font = hoveredFont
		                    local19 += 1
		                endif
                        
		                UnityEngine.Color selectedTargetColor = this.SelectedTargetColor

		                graphic.color = selectedTargetColor

		                if (constant20 == 0)
                            goto INSN_182387F85
                        endif
		                TMPro.TMP_FontAsset selectedFont = this.SelectedFont

		                .font = selectedFont
		                local19 += 1
		            endif
                    
		            UnityEngine.Color disabledTargetColor = this.DisabledTargetColor
		        endif
                

		        graphic.color = disabledTargetColor

		        if (constant26 == 0)
                    goto INSN_182387F85
                endif
		        TMPro.TMP_FontAsset normalFont = this.NormalFont

		        .font = normalFont

		        INSN_182387F85:
		        local19 += 1
		    endif
            

		    if (this._VersionMismatch == False)
                goto INSN_182387FC5
            endif
		    TMPro.TMP_Text versionText = this.VersionText
		    UnityEngine.Color errorColor = this.ErrorColor

		    versionText.color = errorColor

		    INSN_182387FC5:

		    if (this._IsFull == False)
                goto INSN_182387FF8
            endif
		    TMPro.TMP_Text playersText = this.PlayersText
		    UnityEngine.Color errorColor2 = this.ErrorColor

		    playersText.color = errorColor2

		    INSN_182387FF8:
		    UnityEngine.UI.Image hasCharacterIcon = this.HasCharacterIcon

		    UnityEngine.GameObject gameObject2 = hasCharacterIcon.gameObject
		    System.Boolean _HasCharacter = this._HasCharacter

		    StunShared.UI.UIHelper.SetActive(gameObject2, _HasCharacter) //(GameObject gameObject, Boolean isActive)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListEntryComponent
	System.Void .ctor()

		base..ctor()
		return


