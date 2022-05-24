Type: Popup_ServerSettingDetails


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void Awake()
		ProjectM.UI.SimpleStunButton cancelButton = this.CancelButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = cancelButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'OnButtonClick_Cancel' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void OnButtonClick_Cancel()

		System.Type componentType = base.ComponentType
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void OnShow()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void Update()

		if (this._Initialized == False)

		    this.Initialize()
		endif
        
		UnityEngine.RectTransform contentParent = this.ContentParent

		UnityEngine.UI.LayoutRebuilder.MarkLayoutForRebuild(contentParent) //(RectTransform rect)
		UnityEngine.RectTransform loadingRect = this.LoadingRect
		System.Boolean local5 =  == 0

		StunShared.UI.UIHelper.SetActive(loadingRect, local5) //(RectTransform transform, Boolean isActive)
		  = this.
		UnityEngine.RectTransform contentRect = this.ContentRect

		StunShared.UI.UIHelper.SetActive(contentRect, local5) //(RectTransform transform, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void Initialize()
		ulong local1 = 0

		if ( != local1)

		    T value = .Value
		    GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		    this._Initialized = True
		    StunLocalization.LocalizationKey gameSettingsKey = settingsLocalizationMapping.GameSettingsKey
		    UnityEngine.RectTransform contentParent = this.ContentParent
		    LocalizedText headerEntry = this.HeaderEntry

		    LocalizedText localizedText = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<LocalizedText>(headerEntry, contentParent) //(T prefab, RectTransform anchor)

		    localizedText.Set(gameSettingsKey) //(LocalizationKey localizationKey)
		    System.Int64 local10 = 1

		    StunShared.UI.UIHelper.SetActive<LocalizedText>(localizedText, local10) //(T behaviour, Boolean isActive)
		    ulong local11 = 0

		    this.AddValue()

		    this.AddEnabledValue()

		    if (localizedText != 0)
		        GameBalanceSettingsMapping settingsLocalizationMapping2 = this.SettingsLocalizationMapping

		        System.Boolean boolean = settingsLocalizationMapping2.TryGetSettingMapping()

		        if (boolean != False)

		            this.AddValue()
		        endif
                
		        UnityEngine.RectTransform spacingEntry = this.SpacingEntry

		        UnityEngine.GameObject gameObject = spacingEntry.gameObject
		        UnityEngine.RectTransform contentParent2 = this.ContentParent

		        UnityEngine.GameObject gameObject2 = StunShared.UI.UIHelper.InstantiateGameObjectUnderAnchor(gameObject, contentParent2) //(GameObject prefab, RectTransform anchor)
		        System.Int64 local26 = 1

		        StunShared.UI.UIHelper.SetActive(gameObject2, local26) //(GameObject gameObject, Boolean isActive)
		        GameBalanceSettingsMapping settingsLocalizationMapping3 = this.SettingsLocalizationMapping
		        StunLocalization.LocalizationKey playerInteractionSettingsKey = settingsLocalizationMapping3.PlayerInteractionSettingsKey
		        UnityEngine.RectTransform contentParent3 = this.ContentParent
		        LocalizedText headerEntry2 = this.HeaderEntry

		        LocalizedText localizedText2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<LocalizedText>(headerEntry2, contentParent3) //(T prefab, RectTransform anchor)

		        localizedText2.Set(playerInteractionSettingsKey) //(LocalizationKey localizationKey)
		        System.Int64 local33 = 1

		        StunShared.UI.UIHelper.SetActive<LocalizedText>(localizedText2, local33) //(T behaviour, Boolean isActive)
		        GameBalanceSettingsMapping settingsLocalizationMapping4 = this.SettingsLocalizationMapping

		        System.Boolean boolean2 = settingsLocalizationMapping4.TryGetSettingMapping()

		        if (boolean2 == False)
                    goto INSN_180F8585D
                endif

		        this.AddValue()

		        INSN_180F8585D:
		        System.Int64 local39 = 0x38000000

		        this.AddEnabledValue()
		        local39 += constant105

		        this.AddValue()
		        GameBalanceSettingsMapping settingsLocalizationMapping5 = this.SettingsLocalizationMapping

		        System.Boolean boolean3 = settingsLocalizationMapping5.TryGetSettingMapping()

		        if (boolean3 == False)
                    goto INSN_180F8595C
                endif

		        this.AddValue()

		        INSN_180F8595C:
		        UnityEngine.RectTransform spacingEntry2 = this.SpacingEntry

		        UnityEngine.GameObject gameObject3 = spacingEntry2.gameObject
		        UnityEngine.RectTransform contentParent4 = this.ContentParent

		        UnityEngine.GameObject gameObject4 = StunShared.UI.UIHelper.InstantiateGameObjectUnderAnchor(gameObject3, contentParent4) //(GameObject prefab, RectTransform anchor)
		        System.Int64 local55 = 1

		        StunShared.UI.UIHelper.SetActive(gameObject4, local55) //(GameObject gameObject, Boolean isActive)
		        GameBalanceSettingsMapping settingsLocalizationMapping6 = this.SettingsLocalizationMapping

		        System.Boolean boolean4 = settingsLocalizationMapping6.TryGetSettingMapping()

		        if (boolean4 == False)
                    goto INSN_180F859D0
                endif

		        this.AddValue()

		        INSN_180F859D0:
		        System.Int64 local61 = 4
		        System.Object[] local62 = new System.Object[4]

		        if (local63 == constant127)
                    goto INSN_180F85A45
                endif

		        if (local63 == constant129)
                    goto INSN_180F87582
                endif

		        INSN_180F85A45:
		        local62[0] = local63

		        if (local64 == constant132)
                    goto INSN_180F85A9D
                endif

		        if (local64 == constant134)
                    goto INSN_180F875A2
                endif

		        INSN_180F85A9D:
		        local62[1] = local64

		        if (local65 == constant138)
                    goto INSN_180F85AF5
                endif

		        if (local65 == constant140)
                    goto INSN_180F875C2
                endif

		        INSN_180F85AF5:
		        local62[2] = local65

		        if (local65 == constant145)
                    goto INSN_180F85B48
                endif

		        if (local65 == constant147)
                    goto INSN_180F875E2
                endif

		        INSN_180F85B48:
		        local62[3] = local65

		        System.String string = System.String.Format("{0:00}:{1:00} - {2:00}:{3:00}", local62) //(String format, Object[] args)

		        this.AddValue("FromToTimeWeekday", string) //(String identifier, String value)
		        System.Int64 local69 = 4
		        System.Object[] local70 = new System.Object[4]

		        if (local70 == 0)
                    goto INSN_180F85BDA
                endif

		        if (local70 == 0)
                    goto INSN_180F87602
                endif

		        INSN_180F85BDA:
		        local70[0] = local70

		        if (local39 == 0)
                    goto INSN_180F85C2D
                endif

		        if (local39 == 0)
                    goto INSN_180F87622
                endif

		        INSN_180F85C2D:
		        local70[1] = local39

		        if (local39 == 0)
                    goto INSN_180F85C80
                endif

		        if (local39 == 0)
                    goto INSN_180F87642
                endif

		        INSN_180F85C80:
		        local70[2] = local39

		        if (local39 == 0)
                    goto INSN_180F85CD1
                endif

		        if (local39 == 0)
                    goto INSN_180F87662
                endif

		        INSN_180F85CD1:
		        local70[3] = local39

		        System.String string2 = System.String.Format("{0:00}:{1:00} - {2:00}:{3:00}", local70) //(String format, Object[] args)

		        this.AddValue("FromToTimeWeekend", string2) //(String identifier, String value)
		        UnityEngine.RectTransform spacingEntry3 = this.SpacingEntry

		        UnityEngine.GameObject gameObject5 = spacingEntry3.gameObject
		        UnityEngine.RectTransform contentParent5 = this.ContentParent

		        UnityEngine.GameObject gameObject6 = StunShared.UI.UIHelper.InstantiateGameObjectUnderAnchor(gameObject5, contentParent5) //(GameObject prefab, RectTransform anchor)
		        System.Int64 local81 = 1

		        StunShared.UI.UIHelper.SetActive(gameObject6, local81) //(GameObject gameObject, Boolean isActive)
		        GameBalanceSettingsMapping settingsLocalizationMapping7 = this.SettingsLocalizationMapping

		        System.Boolean boolean5 = settingsLocalizationMapping7.TryGetSettingMapping()

		        if (boolean5 == False)
                    goto INSN_180F85D85
                endif

		        this.AddValue()

		        INSN_180F85D85:

		        if (boolean5 != True)
                    goto INSN_180F860FF
                endif
		        System.Int64 local87 = 4
		        System.Object[] local88 = new System.Object[4]

		        if (local89 == constant192)
                    goto INSN_180F85DFC
                endif

		        if (local89 == constant194)
                    goto INSN_180F87682
                endif

		        INSN_180F85DFC:
		        local88[0] = local89

		        if (local90 == constant197)
                    goto INSN_180F85E54
                endif

		        if (local90 == constant199)
                    goto INSN_180F876A8
                endif

		        INSN_180F85E54:
		        local88[1] = local90

		        if (local91 == constant203)
                    goto INSN_180F85EAC
                endif

		        if (local91 == constant205)
                    goto INSN_180F876C8
                endif

		        INSN_180F85EAC:
		        local88[2] = local91

		        if (local91 == constant210)
                    goto INSN_180F85EFF
                endif

		        if (local91 == constant212)
                    goto INSN_180F876E8
                endif

		        INSN_180F85EFF:
		        local88[3] = local91

		        System.String string3 = System.String.Format("{0:00}:{1:00} - {2:00}:{3:00}", local88) //(String format, Object[] args)

		        this.AddValue("FromToTimeWeekday", string3) //(String identifier, String value)
		        System.Int64 local95 = 4
		        System.Object[] local96 = new System.Object[4]

		        if (local96 == 0)
                    goto INSN_180F85F91
                endif

		        if (local96 == 0)
                    goto INSN_180F87708
                endif

		        INSN_180F85F91:
		        local96[0] = local96

		        if (local39 == 0)
                    goto INSN_180F85FE4
                endif

		        if (local39 == 0)
                    goto INSN_180F87728
                endif

		        INSN_180F85FE4:
		        local96[1] = local39

		        if (local39 == 0)
                    goto INSN_180F86037
                endif

		        if (local39 == 0)
                    goto INSN_180F87748
                endif

		        INSN_180F86037:
		        local96[2] = local39

		        if (local39 == 0)
                    goto INSN_180F86088
                endif

		        if (local39 == 0)
                    goto INSN_180F87768
                endif

		        INSN_180F86088:
		        local96[3] = local39

		        System.String string4 = System.String.Format("{0:00}:{1:00} - {2:00}:{3:00}", local96) //(String format, Object[] args)

		        this.AddValue("FromToTimeWeekend", string4) //(String identifier, String value)
		        UnityEngine.RectTransform spacingEntry4 = this.SpacingEntry

		        UnityEngine.GameObject gameObject7 = spacingEntry4.gameObject
		        UnityEngine.RectTransform contentParent6 = this.ContentParent

		        UnityEngine.GameObject gameObject8 = StunShared.UI.UIHelper.InstantiateGameObjectUnderAnchor(gameObject7, contentParent6) //(GameObject prefab, RectTransform anchor)
		        System.Int64 local107 = 1

		        StunShared.UI.UIHelper.SetActive(gameObject8, local107) //(GameObject gameObject, Boolean isActive)

		        INSN_180F860FF:

		        if (gameObject8 == 0)
                    goto INSN_180F86300
                endif
		        GameBalanceSettingsMapping settingsLocalizationMapping8 = this.SettingsLocalizationMapping

		        System.Boolean boolean6 = settingsLocalizationMapping8.TryGetSettingMapping()

		        if (boolean6 == False)
                    goto INSN_180F8614B
                endif

		        this.AddValue()

		        INSN_180F8614B:
		        System.Int64 local113 = 0x38000000
		        local113 += constant253

		        this.AddValue()
		        local113 += constant253

		        this.AddValue()
		        GameBalanceSettingsMapping settingsLocalizationMapping9 = this.SettingsLocalizationMapping

		        System.Boolean boolean7 = settingsLocalizationMapping9.TryGetSettingMapping()

		        if (boolean7 == False)
                    goto INSN_180F86296
                endif

		        this.AddValue()

		        INSN_180F86296:

		        this.AddEnabledValue()

		        this.AddEnabledValue()

		        this.AddEnabledValue()

		        this.AddEnabledValue()

		        INSN_180F86300:
		        System.Int64 local125 = 0x38000000
		        UnityEngine.RectTransform spacingEntry5 = this.SpacingEntry

		        UnityEngine.GameObject gameObject9 = spacingEntry5.gameObject
		        UnityEngine.RectTransform contentParent7 = this.ContentParent

		        UnityEngine.GameObject gameObject10 = StunShared.UI.UIHelper.InstantiateGameObjectUnderAnchor(gameObject9, contentParent7) //(GameObject prefab, RectTransform anchor)
		        System.Int64 local133 = 1

		        StunShared.UI.UIHelper.SetActive(gameObject10, local133) //(GameObject gameObject, Boolean isActive)
		        GameBalanceSettingsMapping settingsLocalizationMapping10 = this.SettingsLocalizationMapping
		        StunLocalization.LocalizationKey worldSettingsKey = settingsLocalizationMapping10.WorldSettingsKey
		        UnityEngine.RectTransform contentParent8 = this.ContentParent
		        LocalizedText headerEntry3 = this.HeaderEntry

		        LocalizedText localizedText3 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<LocalizedText>(headerEntry3, contentParent8) //(T prefab, RectTransform anchor)

		        localizedText3.Set(worldSettingsKey) //(LocalizationKey localizationKey)
		        System.Int64 local140 = 1

		        StunShared.UI.UIHelper.SetActive<LocalizedText>(localizedText3, local140) //(T behaviour, Boolean isActive)
		        GameBalanceSettingsMapping settingsLocalizationMapping11 = this.SettingsLocalizationMapping

		        System.Boolean boolean8 = settingsLocalizationMapping11.TryGetSettingMapping()

		        if (boolean8 == False)
                    goto INSN_180F863FC
                endif

		        this.AddValue()

		        INSN_180F863FC:
		        local125 += constant280

		        this.AddValue()
		        local125 += constant280

		        this.AddValue()
		        local125 += constant280

		        this.AddValue()
		        UnityEngine.RectTransform spacingEntry6 = this.SpacingEntry

		        UnityEngine.GameObject gameObject11 = spacingEntry6.gameObject
		        UnityEngine.RectTransform contentParent9 = this.ContentParent

		        UnityEngine.GameObject gameObject12 = StunShared.UI.UIHelper.InstantiateGameObjectUnderAnchor(gameObject11, contentParent9) //(GameObject prefab, RectTransform anchor)
		        System.Int64 local156 = 1

		        StunShared.UI.UIHelper.SetActive(gameObject12, local156) //(GameObject gameObject, Boolean isActive)
		        GameBalanceSettingsMapping settingsLocalizationMapping12 = this.SettingsLocalizationMapping



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void AddSpacing()
		UnityEngine.RectTransform spacingEntry = this.SpacingEntry

		UnityEngine.GameObject gameObject = spacingEntry.gameObject
		UnityEngine.RectTransform contentParent = this.ContentParent

		UnityEngine.GameObject gameObject2 = StunShared.UI.UIHelper.InstantiateGameObjectUnderAnchor(gameObject, contentParent) //(GameObject prefab, RectTransform anchor)

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void AddHeader(StunLocalization.LocalizationKey headerKey)
		UnityEngine.RectTransform contentParent = this.ContentParent
		LocalizedText headerEntry = this.HeaderEntry

		LocalizedText localizedText = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<LocalizedText>(headerEntry, contentParent) //(T prefab, RectTransform anchor)

		localizedText.Set()

		StunShared.UI.UIHelper.SetActive<LocalizedText>(localizedText, True) //(T behaviour, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void AddValue(System.String identifier, StunLocalization.LocalizationKey valueKey)
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		ulong local4 = 0

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping(identifier, local4) //(String identifier, SettingMapping& mapping)

		if (boolean != False)
		    UnityEngine.RectTransform contentParent = this.ContentParent
		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry settingEntry = this.SettingEntry

		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry popup_ServerSettingDetails_SettingEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(settingEntry, contentParent) //(T prefab, RectTransform anchor)
		    ProjectM.UI.SimpleStunButton tooltipHover = popup_ServerSettingDetails_SettingEntry.TooltipHover

		    System.Boolean isEmpty = .IsEmpty
		    System.Boolean local13 = isEmpty == False

		    StunShared.UI.UIHelper.SetActive(tooltipHover, local13) //(MonoBehaviour behaviour, Boolean isActive)

		    System.Boolean isEmpty2 = .IsEmpty

		    if (isEmpty2 == False)
		        ProjectM.UI.SimpleStunButton tooltipHover2 = popup_ServerSettingDetails_SettingEntry.TooltipHover
		        tooltipHover2.m_NormalTooltipText = local4
		    endif
            
		    LocalizedText headerEntry = popup_ServerSettingDetails_SettingEntry.HeaderEntry

		    headerEntry.Set(local4) //(LocalizationKey localizationKey)
		    LocalizedText valueEntry = popup_ServerSettingDetails_SettingEntry.ValueEntry

		    valueEntry.Set()

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(popup_ServerSettingDetails_SettingEntry, True) //(T behaviour, Boolean isActive)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void AddEnabledValue(System.String identifier, System.Boolean value)
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		ulong local4 = 0

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping(identifier, local4) //(String identifier, SettingMapping& mapping)

		if (boolean != False)
		    UnityEngine.RectTransform contentParent = this.ContentParent
		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry settingEntry = this.SettingEntry

		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry popup_ServerSettingDetails_SettingEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(settingEntry, contentParent) //(T prefab, RectTransform anchor)
		    LocalizedText headerEntry = popup_ServerSettingDetails_SettingEntry.HeaderEntry

		    headerEntry.Set(local4) //(LocalizationKey localizationKey)
		    ProjectM.UI.SimpleStunButton tooltipHover = popup_ServerSettingDetails_SettingEntry.TooltipHover

		    System.Boolean isEmpty = .IsEmpty
		    System.Boolean local15 = isEmpty == False

		    StunShared.UI.UIHelper.SetActive(tooltipHover, local15) //(MonoBehaviour behaviour, Boolean isActive)

		    System.Boolean isEmpty2 = .IsEmpty

		    if (isEmpty2 == False)
		        ProjectM.UI.SimpleStunButton tooltipHover2 = popup_ServerSettingDetails_SettingEntry.TooltipHover
		        tooltipHover2.m_NormalTooltipText = local4
		    endif
            
		    GameBalanceSettingsMapping settingsLocalizationMapping2 = this.SettingsLocalizationMapping

		    if (value != False)
                goto INSN_180F84809
            endif
		    LocalizedText valueEntry = popup_ServerSettingDetails_SettingEntry.ValueEntry

		    INSN_180F84809:
		    LocalizedText valueEntry2 = popup_ServerSettingDetails_SettingEntry.ValueEntry
		    StunLocalization.LocalizationKey enabledKey = settingsLocalizationMapping2.EnabledKey

		    valueEntry2.Set(enabledKey) //(LocalizationKey localizationKey)

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(popup_ServerSettingDetails_SettingEntry, True) //(T behaviour, Boolean isActive)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void AddOnOffValue(System.String identifier, System.Boolean value)
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		ulong local4 = 0

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping(identifier, local4) //(String identifier, SettingMapping& mapping)

		if (boolean != False)
		    UnityEngine.RectTransform contentParent = this.ContentParent
		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry settingEntry = this.SettingEntry

		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry popup_ServerSettingDetails_SettingEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(settingEntry, contentParent) //(T prefab, RectTransform anchor)
		    LocalizedText headerEntry = popup_ServerSettingDetails_SettingEntry.HeaderEntry

		    headerEntry.Set(local4) //(LocalizationKey localizationKey)
		    ProjectM.UI.SimpleStunButton tooltipHover = popup_ServerSettingDetails_SettingEntry.TooltipHover

		    System.Boolean isEmpty = .IsEmpty
		    System.Boolean local15 = isEmpty == False

		    StunShared.UI.UIHelper.SetActive(tooltipHover, local15) //(MonoBehaviour behaviour, Boolean isActive)

		    System.Boolean isEmpty2 = .IsEmpty

		    if (isEmpty2 == False)
		        ProjectM.UI.SimpleStunButton tooltipHover2 = popup_ServerSettingDetails_SettingEntry.TooltipHover
		        tooltipHover2.m_NormalTooltipText = local4
		    endif
            
		    GameBalanceSettingsMapping settingsLocalizationMapping2 = this.SettingsLocalizationMapping

		    if (value != False)
                goto INSN_180F84A29
            endif
		    LocalizedText valueEntry = popup_ServerSettingDetails_SettingEntry.ValueEntry

		    INSN_180F84A29:
		    LocalizedText valueEntry2 = popup_ServerSettingDetails_SettingEntry.ValueEntry
		    StunLocalization.LocalizationKey onKey = settingsLocalizationMapping2.OnKey

		    valueEntry2.Set(onKey) //(LocalizationKey localizationKey)

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(popup_ServerSettingDetails_SettingEntry, True) //(T behaviour, Boolean isActive)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void AddValue(System.String identifier, System.Int32 value, System.Int32 nameValue)
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping()

		if (boolean != False)
		    UnityEngine.RectTransform contentParent = this.ContentParent
		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry settingEntry = this.SettingEntry

		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry popup_ServerSettingDetails_SettingEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(settingEntry, contentParent) //(T prefab, RectTransform anchor)

		    if (nameValue == 0)
		        LocalizedText headerEntry = popup_ServerSettingDetails_SettingEntry.HeaderEntry

		        headerEntry.Set()
		    else

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		        [instruction error - managed method being called is null]
		        LocalizedText headerEntry2 = popup_ServerSettingDetails_SettingEntry.HeaderEntry

		        headerEntry2.Set()
		    endif
            
		    ProjectM.UI.SimpleStunButton tooltipHover = popup_ServerSettingDetails_SettingEntry.TooltipHover

		    System.Boolean isEmpty = .IsEmpty
		    System.Boolean local26 = isEmpty == False

		    StunShared.UI.UIHelper.SetActive(tooltipHover, local26) //(MonoBehaviour behaviour, Boolean isActive)

		    System.Boolean isEmpty2 = .IsEmpty

		    if (isEmpty2 != False)
                goto INSN_180F84FE1
            endif
		    ProjectM.UI.SimpleStunButton tooltipHover2 = popup_ServerSettingDetails_SettingEntry.TooltipHover
		    tooltipHover2.m_NormalTooltipText = local24

		    INSN_180F84FE1:
		    LocalizedText valueEntry = popup_ServerSettingDetails_SettingEntry.ValueEntry

		    System.String string = .ToString()

		    valueEntry.ForceSet(string) //(String text)

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(popup_ServerSettingDetails_SettingEntry, True) //(T behaviour, Boolean isActive)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void AddValue(System.String identifier, System.Single value)
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		ulong local4 = 0

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping(identifier, local4) //(String identifier, SettingMapping& mapping)

		if (boolean != False)
		    UnityEngine.RectTransform contentParent = this.ContentParent
		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry settingEntry = this.SettingEntry

		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry popup_ServerSettingDetails_SettingEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(settingEntry, contentParent) //(T prefab, RectTransform anchor)
		    LocalizedText headerEntry = popup_ServerSettingDetails_SettingEntry.HeaderEntry

		    headerEntry.Set(local4) //(LocalizationKey localizationKey)
		    ProjectM.UI.SimpleStunButton tooltipHover = popup_ServerSettingDetails_SettingEntry.TooltipHover

		    System.Boolean isEmpty = .IsEmpty
		    System.Boolean local16 = isEmpty == False

		    StunShared.UI.UIHelper.SetActive(tooltipHover, local16) //(MonoBehaviour behaviour, Boolean isActive)

		    System.Boolean isEmpty2 = .IsEmpty

		    if (isEmpty2 == False)
		        ProjectM.UI.SimpleStunButton tooltipHover2 = popup_ServerSettingDetails_SettingEntry.TooltipHover
		        tooltipHover2.m_NormalTooltipText = local4
		    endif
            
		    LocalizedText valueEntry = popup_ServerSettingDetails_SettingEntry.ValueEntry
		    ulong local22 = 0
		    System.Int32 2 = 2

		    System.Double double = System.Math.Round(local22, 2) //(Double value, Int32 digits)
		    ulong local25 = 0

		    System.Globalization.CultureInfo invariantCulture = System.Globalization.CultureInfo.InvariantCulture

		    System.String string = .ToString(invariantCulture) //(IFormatProvider provider)

		    valueEntry.ForceSet(string) //(String text)

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(popup_ServerSettingDetails_SettingEntry, True) //(T behaviour, Boolean isActive)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void AddValue(System.String identifier, System.String value)
		GameBalanceSettingsMapping settingsLocalizationMapping = this.SettingsLocalizationMapping
		ulong local4 = 0

		System.Boolean boolean = settingsLocalizationMapping.TryGetSettingMapping(identifier, local4) //(String identifier, SettingMapping& mapping)

		if (boolean != False)
		    UnityEngine.RectTransform contentParent = this.ContentParent
		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry settingEntry = this.SettingEntry

		    ProjectM.UI.Popup_ServerSettingDetails_SettingEntry popup_ServerSettingDetails_SettingEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(settingEntry, contentParent) //(T prefab, RectTransform anchor)
		    LocalizedText headerEntry = popup_ServerSettingDetails_SettingEntry.HeaderEntry

		    headerEntry.Set(local4) //(LocalizationKey localizationKey)
		    ProjectM.UI.SimpleStunButton tooltipHover = popup_ServerSettingDetails_SettingEntry.TooltipHover

		    System.Boolean isEmpty = .IsEmpty
		    System.Boolean local15 = isEmpty == False

		    StunShared.UI.UIHelper.SetActive(tooltipHover, local15) //(MonoBehaviour behaviour, Boolean isActive)

		    System.Boolean isEmpty2 = .IsEmpty

		    if (isEmpty2 == False)
		        ProjectM.UI.SimpleStunButton tooltipHover2 = popup_ServerSettingDetails_SettingEntry.TooltipHover
		        tooltipHover2.m_NormalTooltipText = local4
		    endif
            
		    LocalizedText valueEntry = popup_ServerSettingDetails_SettingEntry.ValueEntry

		    valueEntry.ForceSet(value) //(String text)

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.Popup_ServerSettingDetails_SettingEntry>(popup_ServerSettingDetails_SettingEntry, True) //(T behaviour, Boolean isActive)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void OnClose()
		UnityEngine.RectTransform contentParent = this.ContentParent
		this._Initialized = False

		System.Int32 childCount = contentParent.childCount
		UnityEngine.RectTransform contentParent2 = this.ContentParent

		UnityEngine.Transform child = contentParent2.GetChild(childCount) //(Int32 index)

		UnityEngine.GameObject gameObject = child.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != False)
		    UnityEngine.RectTransform contentParent3 = this.ContentParent

		    UnityEngine.Transform child2 = contentParent3.GetChild(childCount) //(Int32 index)

		    UnityEngine.GameObject gameObject2 = child2.gameObject

		    UnityEngine.Object.Destroy(gameObject2) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputDown = inputState.IsInputDown(0x40000000) //(InputFlag flag)

		if (isInputDown != False)

		    this.Close()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails
	System.Void .ctor()

		base..ctor()
		return


