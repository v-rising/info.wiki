Type: ServerInfoContainer


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerInfoContainer
	System.Void SetData(System.Nullable`1<ProjectM.ServerInfoContainer/Data> d)
		ulong local2 = 0
		System.Int32 80 = 80
		  = d.
		ulong local3 = 0
		UnityEngine.RectTransform serverInfoRect = this.ServerInfoRect

		StunShared.UI.UIHelper.SetActive(serverInfoRect, local2) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform noServerSelectedRect = this.NoServerSelectedRect
		System.Boolean local7 =  == 0

		StunShared.UI.UIHelper.SetActive(noServerSelectedRect, local7) //(RectTransform transform, Boolean isActive)

		if ( != 0)
		    UnityEngine.RectTransform serverInfoRect2 = this.ServerInfoRect

		    UnityEngine.UI.LayoutRebuilder.MarkLayoutForRebuild(serverInfoRect2) //(RectTransform rect)

		    T value = serverInfoRect2.Value
		    ProjectM.UI.SimpleStunButton hardcoreIcon = this.HardcoreIcon
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    [instruction error - managed method being called is null]
		    TMPro.TMP_Text nameText = this.NameText

		    nameText.set_text()

		    ProjectM.UI.TextFilterer textFilterer = ProjectM.UI.TextFilterer.Create()
		    ulong local20 = 0
		    TMPro.TMP_Text descriptionText = this.DescriptionText
		     += 

		    System.String string = nameText.FilterText()

		    descriptionText.text = string
		    UnityEngine.RectTransform descriptionParent = this.DescriptionParent

		    System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>()
		    System.Boolean local26 = isNullOrEmpty == False

		    [instruction error - managed method being called is null]
		    LocalizedText latencyText = this.LatencyText

		    StunShared.UI.UIHelper.SetActive<LocalizedText>()

		    if ( != local20)
		        LocalizedText latencyText2 = this.LatencyText

		        System.Int32 value2 = .Value

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		        latencyText2.SetKeyValue()
		    endif
            

		    if ( == local20)
                goto INSN_180C3ABFB
            endif

		    INSN_180C3ABFB:
		    LocalizedText playersText = this.PlayersText
		    System.Boolean local38 = constant53 != 0

		    StunShared.UI.UIHelper.SetActive<LocalizedText>(playersText, local38) //(T behaviour, Boolean isActive)

		    if ( == local20)
                goto INSN_180C3ACE8
            endif

		    if ( == local20)
                goto INSN_180C3ACE8
            endif
		    LocalizedText playersText2 = this.PlayersText

		    System.Int32 value3 = .Value

		    StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()

		    playersText2.SetKeyValue()
		    LocalizedText playersText3 = this.PlayersText

		    System.Int32 value4 = .Value

		    StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()

		    playersText3.SetKeyValue()

		    INSN_180C3ACE8:
		    LocalizedText daysPlayedText = this.DaysPlayedText

		    StunShared.UI.UIHelper.SetActive<LocalizedText>()

		    if ( == local20)
                goto INSN_180C3AD65
            endif
		    LocalizedText daysPlayedText2 = this.DaysPlayedText

		    System.Int32 value5 = .Value

		    StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()

		    daysPlayedText2.SetKeyValue()

		    INSN_180C3AD65:
		    LocalizedText gameModeText = this.GameModeText

		    System.String string2 = localizedKeyValue4.ToString()
		    local67 = localizedKeyValue4

		    StunLocalization.LocalizedKeyValue localizedKeyValue5 = StunLocalization.LocalizedKeyValue.Create()

		    gameModeText.SetKeyValue()
		    ProjectM.UI.SimpleStunButton standardSettingsIcon = this.StandardSettingsIcon

		    [instruction error - managed method being called is null]
		    ProjectM.UI.SimpleStunButton dedicatedServerIcon = this.DedicatedServerIcon

		    [instruction error - managed method being called is null]
		    ProjectM.UI.SimpleStunButton hasCharacterIcon = this.HasCharacterIcon

		    [instruction error - managed method being called is null]
		    ProjectM.UI.SimpleStunButton friendsPlayingIcon = this.FriendsPlayingIcon

		    [instruction error - managed method being called is null]
		    ProjectM.UI.SimpleStunButton hardcoreIcon2 = this.HardcoreIcon

		    [instruction error - managed method being called is null]
		    UnityEngine.RectTransform passwordRoot = this.PasswordRoot

		    [instruction error - managed method being called is null]
		    TMPro.TMP_InputField passwordInputField = this.PasswordInputField

		    passwordInputField.SetTextWithoutNotify()
		    UnityEngine.RectTransform playersRoot = this.PlayersRoot

		    [instruction error - managed method being called is null]
		    TMPro.TMP_InputField playersInputField = this.PlayersInputField

		    System.String string3 = .ToString()

		    playersInputField.SetTextWithoutNotify(string3) //(String input)

		    if ( != local20)
                goto INSN_180C3AECC
            endif

		    INSN_180C3AECC:

		    System.Boolean value6 = .Value
		    System.Boolean local93 = value6 == False

		    if ( == local20)
                goto INSN_180C3AF01
            endif

		    ProjectM.CastleHeartDamageMode value7 = .Value
		    System.Boolean local95 = value7 != constant98

		    INSN_180C3AF01:
		    UnityEngine.RectTransform scarySettingsParent = this.ScarySettingsParent

		    StunShared.UI.UIHelper.SetActive(scarySettingsParent, local93) //(RectTransform transform, Boolean isActive)
		    LocalizedText bloodBoundItems = this.BloodBoundItems

		    StunShared.UI.UIHelper.SetActive<LocalizedText>(bloodBoundItems, local93) //(T behaviour, Boolean isActive)
		    GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		    LocalizedText bloodBoundItems2 = this.BloodBoundItems

		    System.String string4 = StunLocalization.Localization.Get()

		    StunLocalization.LocalizedKeyValue localizedKeyValue6 = StunLocalization.LocalizedKeyValue.Create()

		    bloodBoundItems2.SetKeyValue()
		    LocalizedText bloodFountainDestroyMode = this.BloodFountainDestroyMode

		    StunShared.UI.UIHelper.SetActive<LocalizedText>(bloodFountainDestroyMode, local95) //(T behaviour, Boolean isActive)

		    if ( == 0)
                goto INSN_180C3B062
            endif
		    GameBalanceSettingsMapping settingsLocalizationMapping2 = this.SettingsLocalizationMapping

		    ProjectM.CastleHeartDamageMode value8 = .Value

		    System.Boolean boolean = settingsLocalizationMapping2.TryGetSettingMapping()

		    if (boolean == False)
                goto INSN_180C3B062
            endif
		    LocalizedText bloodFountainDestroyMode2 = this.BloodFountainDestroyMode

		    System.String string5 = StunLocalization.Localization.Get()

		    StunLocalization.LocalizedKeyValue localizedKeyValue7 = StunLocalization.LocalizedKeyValue.Create()

		    bloodFountainDestroyMode2.SetKeyValue()

		    INSN_180C3B062:

		    if ( == 0)
                goto INSN_180C3B085
            endif
		    TMPro.TMP_InputField passwordInputField2 = this.PasswordInputField

		    if (passwordInputField2 == 0)
                goto INSN_180C3B085
            endif

		    passwordInputField2.Select()

		    INSN_180C3B085:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerInfoContainer
	System.Void .ctor()

		base..ctor()
		return


