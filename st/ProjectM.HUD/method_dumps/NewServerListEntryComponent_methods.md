Type: NewServerListEntryComponent


	Generated Pseudocode:

	Declaring Type: NewServerListEntryComponent
	System.Void Initialize(System.Action`1<NewServerListEntryComponent> onClick, System.Action`1<NewServerListEntryComponent> onDoubleClick, System.Action`1<NewServerListEntryComponent> onDeleteClicked)
		NewServerListEntryComponent/<>c__DisplayClass32_0 enumeratorInstance = new NewServerListEntryComponent/<>c__DisplayClass32_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onClick = onClick
		enumeratorInstance.<>4__this = this
		enumeratorInstance.onDeleteClicked = onDeleteClicked
		ProjectM.UI.SimpleStunButton button = this.Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = button.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(enumeratorInstance, {'<Initialize>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton recommendedIcon = this.RecommendedIcon
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = recommendedIcon.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(enumeratorInstance, {'<Initialize>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hasPasswordIcon = this.HasPasswordIcon
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = hasPasswordIcon.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(enumeratorInstance, {'<Initialize>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.SimpleStunButton dedicatedServerIcon = this.DedicatedServerIcon
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = dedicatedServerIcon.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(enumeratorInstance, {'<Initialize>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		ProjectM.UI.SimpleStunButton approvedSettingsIcon = this.ApprovedSettingsIcon
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = approvedSettingsIcon.m_OnClick
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(enumeratorInstance, {'<Initialize>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction5) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hasCharacterIcon = this.HasCharacterIcon
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = hasCharacterIcon.m_OnClick
		UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		unityAction6..ctor(enumeratorInstance, {'<Initialize>b__5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick6.AddListener(unityAction6) //(UnityAction call)
		ProjectM.UI.SimpleStunButton friendsPlayingIcon = this.FriendsPlayingIcon
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick7 = friendsPlayingIcon.m_OnClick
		UnityEngine.Events.UnityAction unityAction7 = new UnityEngine.Events.UnityAction()

		unityAction7..ctor(enumeratorInstance, {'<Initialize>b__6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick7.AddListener(unityAction7) //(UnityAction call)
		ProjectM.UI.SimpleStunButton hardCoreIcon = this.HardCoreIcon
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick8 = hardCoreIcon.m_OnClick
		UnityEngine.Events.UnityAction unityAction8 = new UnityEngine.Events.UnityAction()

		unityAction8..ctor(enumeratorInstance, {'<Initialize>b__7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick8.AddListener(unityAction8) //(UnityAction call)
		ProjectM.UI.SimpleStunButton deleteEntryIcon = this.DeleteEntryIcon

		[instruction error - managed method being called is null]

		if (enumeratorInstance.onDeleteClicked != 0)
		    ProjectM.UI.SimpleStunButton deleteEntryIcon2 = this.DeleteEntryIcon
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick9 = deleteEntryIcon2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction9 = new UnityEngine.Events.UnityAction()

		    unityAction9..ctor(enumeratorInstance, {'<Initialize>b__8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick9.AddListener(unityAction9) //(UnityAction call)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: NewServerListEntryComponent
	System.Void RefreshData(ProjectM.UI.ServerListEntryUIData uiData, System.Boolean isSelected)
		  = uiData.
		this.Data = constant14
		  = uiData.
		this. = 
		  = uiData.
		this. = constant14
		  = uiData.
		this. = 
		  = uiData.
		this. = constant14
		  = uiData.
		this. = 
		  = uiData.
		this. = constant14
		  = uiData.
		this. = 
		this. = constant14
		System.Int64 local6 = 1

		if ( == 0)
		endif
        
		UnityEngine.RectTransform offlineNode = this.OfflineNode
		System.Boolean local9 = local6 != 0

		[instruction error - managed method being called is null]
		ulong local11 = 0

		if ( != local11)
            goto INSN_18082DDC5
        endif
		System.Boolean local12 =  == local11

		INSN_18082DDC5:
		UnityEngine.RectTransform onlineNode = this.OnlineNode
		local9 = local12

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_18082DE0A
        endif

		if ( == 0)
            goto INSN_18082DE33
        endif
		LocalizedText offlineText = this.OfflineText

		INSN_18082DE0A:
		LocalizedText offlineText2 = this.OfflineText
		StunLocalization.LocalizationKey serverOfflineKey = this.ServerOfflineKey

		offlineText2.Set(serverOfflineKey) //(LocalizationKey localizationKey)

		INSN_18082DE33:
		ProjectM.UI.SimpleStunButton button = this.Button
		  = uiData.
		  = uiData.
		  = uiData.
		  = uiData.
		  = uiData.
		  = uiData.
		  = uiData.
		  = uiData.

		button.ForceHilight = isSelected
		LocalizedText nameText = this.NameText

		nameText.ForceSet()
		LocalizedText gameModeText = this.GameModeText

		System.String string = local12.ToString()
		local27 = local12

		gameModeText.ForceSet(string) //(String text)
		LocalizedText gameModeText2 = this.GameModeText
		TMPro.TextMeshProUGUI Text = gameModeText2.<Text>k__BackingField

		if (local27 == False)
            goto INSN_18082DF8F
        endif

		if (local27 != True)
            goto INSN_18082DF8F
        endif

		INSN_18082DF8F:
		UnityEngine.Color color_GameMode_PvE = this.Color_GameMode_PvE

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit(color_GameMode_PvE) //(Color c)
		System.Int32 local37 = color32.rgba

		StunShared.UI.UIHelper.SetColor()
		TMPro.TMP_Text playersConnectedText = this.PlayersConnectedText

		System.String string2 = System.String.Format("{0}/{1}", color32, color32) //(String format, Object arg0, Object arg1)

		playersConnectedText.text = string2
		TMPro.TMP_Text clanSizeText = this.ClanSizeText

		System.String string3 = System.String.Format("{0}", string2) //(String format, Object arg0)

		clanSizeText.text = string3
		TMPro.TMP_Text playersConnectedText2 = this.PlayersConnectedText
		UnityEngine.Color serverFullColor = this.ServerFullColor

		playersConnectedText2.color = serverFullColor
		ProjectM.UI.SimpleStunButton recommendedIcon = this.RecommendedIcon

		UnityEngine.GameObject gameObject = recommendedIcon.gameObject
		ulong local51 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local51) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton hasPasswordIcon = this.HasPasswordIcon
		ulong local53 = 0

		UnityEngine.GameObject gameObject2 = hasPasswordIcon.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, local53) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton dedicatedServerIcon = this.DedicatedServerIcon
		ulong local57 = 0

		UnityEngine.GameObject gameObject3 = dedicatedServerIcon.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject3, local57) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton friendsPlayingIcon = this.FriendsPlayingIcon

		UnityEngine.GameObject gameObject4 = friendsPlayingIcon.gameObject

		System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>()
		System.Boolean local64 = isNullOrEmpty == False

		StunShared.UI.UIHelper.SetActive(gameObject4, local64) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton hardCoreIcon = this.HardCoreIcon
		ulong local67 = 0

		UnityEngine.GameObject gameObject5 = hardCoreIcon.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject5, local67) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton approvedSettingsIcon = this.ApprovedSettingsIcon
		ulong local71 = 0

		UnityEngine.GameObject gameObject6 = approvedSettingsIcon.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject6, local71) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton hasCharacterIcon = this.HasCharacterIcon
		ulong local75 = 0

		UnityEngine.GameObject gameObject7 = hasCharacterIcon.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject7, local75) //(GameObject gameObject, Boolean isActive)

		if (gameObject7 == 0)
            goto INSN_18082E215
        endif

		if (gameObject7 == 0)
            goto INSN_18082E1FF
        endif

		if (gameObject7 != 1)
            goto INSN_18082E239
        endif
		TMPro.TMP_Text activityText = this.ActivityText

		INSN_18082E1FF:
		TMPro.TMP_Text activityText2 = this.ActivityText

		INSN_18082E215:
		TMPro.TMP_Text activityText3 = this.ActivityText

		activityText3.text = "Sparse"

		INSN_18082E239:
		StunLocalization.LocalizationKey recommendedKey = this.RecommendedKey
		ProjectM.UI.SimpleStunButton recommendedIcon2 = this.RecommendedIcon

		this.ShowIcon(recommendedIcon2, recommendedKey) //(SimpleStunButton button, LocalizationKey key)
		StunLocalization.LocalizationKey hasPasswordKey = this.HasPasswordKey
		ProjectM.UI.SimpleStunButton hasPasswordIcon2 = this.HasPasswordIcon

		this.ShowIcon(hasPasswordIcon2, hasPasswordKey) //(SimpleStunButton button, LocalizationKey key)
		StunLocalization.LocalizationKey dedicatedServerKey = this.DedicatedServerKey
		ProjectM.UI.SimpleStunButton dedicatedServerIcon2 = this.DedicatedServerIcon

		this.ShowIcon(dedicatedServerIcon2, dedicatedServerKey) //(SimpleStunButton button, LocalizationKey key)
		StunLocalization.LocalizationKey friendsPlayingKey = this.FriendsPlayingKey
		ProjectM.UI.SimpleStunButton friendsPlayingIcon2 = this.FriendsPlayingIcon
		ulong local92 = 0
		System.Int64 local93 = 1

		System.String string4 = StunLocalization.Localization.Get(friendsPlayingKey, local93) //(LocalizationKey key, Boolean logIfNotExists)

		System.String string5 = System.String.Concat(string4, "
        ", local92) //(String str0, String str1, String str2)

		if (friendsPlayingIcon2.IsHovered == False)
            goto INSN_18082E36B
        endif

		UnityEngine.GameObject gameObject8 = friendsPlayingIcon2.gameObject

		System.Boolean activeInHierarchy = gameObject8.activeInHierarchy

		if (activeInHierarchy == False)
            goto INSN_18082E36B
        endif

		UnityEngine.Transform transform = friendsPlayingIcon2.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		System.Int32 5 = 5

		ProjectM.UI.TooltipManagerComponent.SetTooltip()

		INSN_18082E36B:
		StunLocalization.LocalizationKey approvedSettingsKey = this.ApprovedSettingsKey
		ProjectM.UI.SimpleStunButton approvedSettingsIcon2 = this.ApprovedSettingsIcon

		this.ShowIcon(approvedSettingsIcon2, approvedSettingsKey) //(SimpleStunButton button, LocalizationKey key)
		StunLocalization.LocalizationKey hasCharacterKey = this.HasCharacterKey
		ProjectM.UI.SimpleStunButton hasCharacterIcon2 = this.HasCharacterIcon

		this.ShowIcon(hasCharacterIcon2, hasCharacterKey) //(SimpleStunButton button, LocalizationKey key)
		StunLocalization.LocalizationKey hardCoreKey = this.HardCoreKey
		ProjectM.UI.SimpleStunButton hardCoreIcon2 = this.HardCoreIcon

		this.ShowIcon(hardCoreIcon2, hardCoreKey) //(SimpleStunButton button, LocalizationKey key)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: NewServerListEntryComponent
	UnityEngine.Color GetGameModeColor(ProjectM.GameModeType gameMode, System.Boolean isHardCore)

		if (isHardCore != False)

		    if (isHardCore == True)

		        if (il2cppMethodInfo == 0)
		              = gameMode.
		            this. = 
		            return this
		        endif
                
		          = gameMode.
		        this. = 
		        return this
		    endif
            
		      = gameMode.
		    this. = 
		    return this



	Generated Pseudocode:

	Declaring Type: NewServerListEntryComponent
	System.Void ShowIcon(ProjectM.UI.SimpleStunButton button, StunLocalization.LocalizationKey key)

		if (button.IsHovered != False)

		    UnityEngine.GameObject gameObject = button.gameObject

		    System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		    if (activeInHierarchy != False)

		        UnityEngine.Transform transform = button.transform

		        UnityEngine.Vector3 position = .position
		        System.Single single = position.z
		        System.Int32 5 = 5

		        ProjectM.UI.TooltipManagerComponent.SetTooltip()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: NewServerListEntryComponent
	System.Void ShowIcon(ProjectM.UI.SimpleStunButton button, System.String text)

		if (button.IsHovered != False)

		    UnityEngine.GameObject gameObject = button.gameObject

		    System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		    if (activeInHierarchy != False)

		        UnityEngine.Transform transform = button.transform

		        UnityEngine.Vector3 position = .position
		        System.Int32 5 = 5

		        ProjectM.UI.TooltipManagerComponent.SetTooltip()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: NewServerListEntryComponent
	System.Void .ctor()

		base..ctor()
		return


