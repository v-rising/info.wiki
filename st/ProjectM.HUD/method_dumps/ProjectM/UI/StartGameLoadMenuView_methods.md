Type: StartGameLoadMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Boolean get_WaitingForPlatformInit()
		System.Boolean WaitingForPlatformInit = this.<WaitingForPlatformInit>k__BackingField
		return WaitingForPlatformInit



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void set_WaitingForPlatformInit(System.Boolean value)
		this.<WaitingForPlatformInit>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	ProjectM.Auth.PlatformInitState get_PlatformInitState()
		ProjectM.Auth.PlatformInitState PlatformInitState = this.<PlatformInitState>k__BackingField
		return PlatformInitState



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void set_PlatformInitState(ProjectM.Auth.PlatformInitState value)
		this.<PlatformInitState>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void Awake()
		UnityEngine.RectTransform errorNode = this.ErrorNode
		ulong local3 = 0
		this.<WaitingForPlatformInit>k__BackingField = True

		StunShared.UI.UIHelper.SetActive(errorNode, local3) //(RectTransform transform, Boolean isActive)
		ProjectM.UI.SimpleStunButton exitButton = this.ExitButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = exitButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'ExitGame' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton exitButtonAnalytics = this.ExitButtonAnalytics
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = exitButtonAnalytics.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'ExitGame' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.SimpleStunButton exitButtonNDA = this.ExitButtonNDA
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = exitButtonNDA.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'ExitGame' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.StunVideoPlayer videoPlayer = this.VideoPlayer
		UnityEngine.Video.VideoPlayer player = videoPlayer.Player
		ulong local21 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.SoundSettings sound = clientSettings.Sound
		System.Single uIVolume = sound.UIVolume
		ulong local25 = 0

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.SoundSettings sound2 = clientSettings2.Sound
		System.Single local28 = uIVolume * sound2.MasterVolume
		ulong local30 = 0

		player.SetDirectAudioVolume(local30, local28) //(UInt16 trackIndex, Single volume)
		ProjectM.UI.SimpleStunButton acceptButtonAnalytics = this.AcceptButtonAnalytics
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = acceptButtonAnalytics.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'<Awake>b__53_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		ProjectM.UI.SimpleStunButton acceptButtonNDA = this.AcceptButtonNDA
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = acceptButtonNDA.m_OnClick
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'<Awake>b__53_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction5) //(UnityAction call)
		ProjectM.UI.SimpleStunButton ndaPrivacyPolicyButton = this.NdaPrivacyPolicyButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = ndaPrivacyPolicyButton.m_OnClick
		UnityEngine.Events.UnityAction <>9__53_2 = ProjectM.UI.StartGameLoadMenuView/<>c.<>9__53_2

		if (<>9__53_2 == 0)
		    ProjectM.UI.StartGameLoadMenuView/<>c <>c = ProjectM.UI.StartGameLoadMenuView/<>c.<>9
		    UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		    unityAction6..ctor(<>c, {'<Awake>b__53_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.StartGameLoadMenuView/<>c.<>9 = unityAction6
		endif
        

		m_OnClick6.AddListener(<>9__53_2) //(UnityAction call)
		ProjectM.UI.SimpleStunButton ndaTosButton = this.NdaTosButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick7 = ndaTosButton.m_OnClick
		UnityEngine.Events.UnityAction <>9__53_3 = ProjectM.UI.StartGameLoadMenuView/<>c.<>9__53_3

		if (<>9__53_3 != 0)
            goto INSN_180C45307
        endif
		ProjectM.UI.StartGameLoadMenuView/<>c <>c2 = ProjectM.UI.StartGameLoadMenuView/<>c.<>9
		UnityEngine.Events.UnityAction unityAction7 = new UnityEngine.Events.UnityAction()

		unityAction7..ctor(<>c2, {'<Awake>b__53_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.UI.StartGameLoadMenuView/<>c.<>9 = unityAction7

		INSN_180C45307:

		m_OnClick7.AddListener(unityAction7) //(UnityAction call)
		UnityEngine.UI.Scrollbar ndaScrollbar = this.NdaScrollbar
		this._NdaScrollMaxValue = 2
		UnityEngine.UI.Scrollbar/ScrollEvent m_OnValueChanged = ndaScrollbar.m_OnValueChanged

		m_OnValueChanged.RemoveAllListeners()
		UnityEngine.UI.Scrollbar ndaScrollbar2 = this.NdaScrollbar

		ndaScrollbar2.value = 1
		ulong local60 = 0

		ProjectM.ClientSettings clientSettings3 = ProjectM.SettingsManager.ClientSettings
		ProjectM.InterfaceSettings interface = clientSettings3.Interface
		ProjectM.UI.StunVideoPlayer videoPlayer2 = this.VideoPlayer

		if (interface.SkipIntroCinematic == False)
            goto INSN_180C453AB
        endif

		INSN_180C453AB:
		ProjectM.UI.StunVideoAsset longClip = this.LongClip

		videoPlayer2.SetAsset(longClip) //(StunVideoAsset videoAsset)
		ProjectM.UI.StunVideoPlayer videoPlayer3 = this.VideoPlayer
		UnityEngine.Video.VideoPlayer player2 = videoPlayer3.Player
		UnityEngine.Video.VideoPlayer/ErrorEventHandler errorEventHandler = new UnityEngine.Video.VideoPlayer/ErrorEventHandler()

		errorEventHandler..ctor(this, {'VideoPlayer_errorReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		player2.add_errorReceived(errorEventHandler) //(ErrorEventHandler value)
		ProjectM.UI.StunVideoPlayer videoPlayer4 = this.VideoPlayer
		UnityEngine.Video.VideoPlayer player3 = videoPlayer4.Player
		UnityEngine.Video.VideoPlayer/EventHandler eventHandler = new UnityEngine.Video.VideoPlayer/EventHandler()

		eventHandler..ctor(this, {'VideoPlayer_started' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		player3.add_started(eventHandler) //(EventHandler value)

		UnityEngine.Shader.SetGlobalFloat("_g_GammaCorrection", 2.200000047683716) //(String name, Single value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void VideoPlayer_errorReceived(UnityEngine.Video.VideoPlayer source, System.String message)
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		_StudioManagerSystem.PlayMusic = True
		this._State = 2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void VideoPlayer_started(UnityEngine.Video.VideoPlayer source)
		this._CinematicLoaded = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void ExitGame()
		ulong local1 = 0

		UnityEngine.Application.Quit()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void Start()
		ulong local1 = 0
		this._State = local1
		System.Int64 local3 = 1
		this._PreLoadTime = local1

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", local3) //(String name, Boolean includeInactive)

		if (world != 0)

		    ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()
		endif
        
		this._SteamPlatformSystem = local1
		ulong local6 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		this._StudioManagerSystem = orCreateSystem
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		_StudioManagerSystem.PlayMusic = False
		ProjectM.UI.TMP_LinkClickHandler _BetaInfoTextClickHandler = this._BetaInfoTextClickHandler
		ProjectM.UI.LinkClickedEvent onLinkClicked = _BetaInfoTextClickHandler.<onLinkClicked>k__BackingField

		onLinkClicked.RemoveAllListeners()
		ProjectM.UI.TMP_LinkClickHandler _BetaInfoTextClickHandler2 = this._BetaInfoTextClickHandler
		ProjectM.UI.LinkClickedEvent onLinkClicked2 = _BetaInfoTextClickHandler2.<onLinkClicked>k__BackingField
		UnityEngine.Events.UnityAction`1<System.String> <>9__57_0 = ProjectM.UI.StartGameLoadMenuView/<>c.<>9__57_0

		if (<>9__57_0 != 0)
            goto INSN_180C456AD
        endif
		ProjectM.UI.StartGameLoadMenuView/<>c <>c = ProjectM.UI.StartGameLoadMenuView/<>c.<>9
		UnityEngine.Events.UnityAction`1<System.String> unityAction = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction..ctor(<>c, {'<Start>b__57_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.UI.StartGameLoadMenuView/<>c.<>9 = unityAction

		INSN_180C456AD:

		onLinkClicked2.AddListener(unityAction) //(UnityAction`1 call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void SetMuteMusic(System.Boolean mute)
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		_StudioManagerSystem.PlayMusic = mute
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void Update()
		ulong local3 = 0
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		UnityEngine.CanvasGroup loadingHolder = this.LoadingHolder

		if (this._State <= 1)
		else
		endif
        

		loadingHolder.alpha = 1
		ProjectM.UI.StartGameLoadMenuView/State _State = this._State

		if (_State > 7)
            goto INSN_180C45A08
        endif
		_State += constant14
		ulong local16 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		this._CinematicStartTime = deltaTime
		ProjectM.Auth.SteamPlatformSystem _SteamPlatformSystem = this._SteamPlatformSystem

		System.Boolean boolean = _SteamPlatformSystem.TryGetInitResult()

		if (boolean == False)
            goto INSN_180C45A08
        endif

		if (this._SteamInitializeState != 1)
            goto INSN_180C459F5
        endif
		ulong local21 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.InterfaceSettings interface = clientSettings.Interface
		System.String language = interface.Language

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(language) //(String value)

		if (isNullOrEmpty == False)
            goto INSN_180C459C4
        endif
		ulong local27 = 0

		System.String currentGameLanguage = Steamworks.SteamApps.GetCurrentGameLanguage()
		ulong local29 = 0

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.InterfaceSettings interface2 = clientSettings2.Interface
		interface2.Language = currentGameLanguage

		StunLocalization.Localization.LoadLanguage(currentGameLanguage) //(String language)

		INSN_180C459C4:
		System.Single _CinematicStartTime = this._CinematicStartTime
		ProjectM.UI.StunVideoPlayer videoPlayer = this.VideoPlayer

		videoPlayer.Play()
		this._State = 1

		INSN_180C459F5:
		System.Single loadTime = this.LoadTime
		this._LoadTime = loadTime
		this._State = 3

		INSN_180C45A08:
		System.Single _LoadTime = this._LoadTime

		System.Boolean isNaN = System.Single.IsNaN(1) //(Single f)

		if (isNaN != False)
            goto INSN_180C45A28
        endif

		if (1 <= _LoadTime)
            goto INSN_180C45A2B
        endif

		INSN_180C45A28:

		INSN_180C45A2B:
		UnityEngine.UI.Image loadProgress = this.LoadProgress

		loadProgress.fillAmount = _LoadTime
		UnityEngine.UI.Image holdToSkipImage = this.HoldToSkipImage
		ulong local43 = 0

		UnityEngine.RectTransform rectTransform = holdToSkipImage.rectTransform
		UnityEngine.UI.Image holdToSkipImage2 = this.HoldToSkipImage
		System.Single m_FillAmount = holdToSkipImage2.m_FillAmount
		ulong local47 = 0

		StunShared.UI.UIHelper.SetActive(rectTransform, local43) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform errorNode = this.ErrorNode

		StunShared.UI.UIHelper.SetActive(errorNode, local8) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform betaTermsNode = this.BetaTermsNode

		StunShared.UI.UIHelper.SetActive(betaTermsNode, local9) //(RectTransform transform, Boolean isActive)
		UnityEngine.RectTransform ndaNode = this.NdaNode

		StunShared.UI.UIHelper.SetActive(ndaNode, local10) //(RectTransform transform, Boolean isActive)
		ulong local56 = 0
		UnityEngine.RectTransform logoNode = this.LogoNode

		StunShared.UI.UIHelper.SetActive(logoNode, local56) //(RectTransform transform, Boolean isActive)
		return

		if (this._CinematicLoaded == currentGameLanguage)
            goto INSN_180C45BAE
        endif
		ProjectM.UI.StunVideoPlayer videoPlayer2 = this.VideoPlayer

		System.Boolean isPlaying = videoPlayer2.isPlaying

		if (isPlaying != False)
            goto INSN_180C45BAE
        endif
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		_StudioManagerSystem.PlayMusic = True
		this._State = 2
		ulong local62 = 0

		ProjectM.ClientSettings clientSettings3 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings3.GameClient
		gameClient.HasSeenCinematic = True
		ulong local65 = 0

		ProjectM.ClientSettings clientSettings4 = ProjectM.SettingsManager.ClientSettings
		ulong local67 = 0
		System.Int64 local68 = 1
		System.String localPath = ProjectM.ClientSettings.LocalPath

		clientSettings4.SaveToPath(localPath, local68, local67) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)

		INSN_180C45BAE:
		ulong local70 = 0

		System.Boolean anyKey = UnityEngine.Input.anyKey
		UnityEngine.UI.Image holdToSkipImage3 = this.HoldToSkipImage

		if (anyKey != False)
            goto INSN_180C45BFA
        endif
		ulong local74 = 0

		System.Single deltaTime2 = UnityEngine.Time.deltaTime
		m_FillAmount = local73

		holdToSkipImage3.fillAmount = m_FillAmount

		INSN_180C45BFA:
		ulong local78 = 0

		System.Single deltaTime3 = UnityEngine.Time.deltaTime
		m_FillAmount = deltaTime3

		holdToSkipImage3.fillAmount = m_FillAmount
		LocalizedText holdToSkipText = this.HoldToSkipText

		UnityEngine.Color color = .GetColor()
		UnityEngine.UI.Image holdToSkipImage4 = this.HoldToSkipImage
		System.Single m_FillAmount2 = holdToSkipImage4.m_FillAmount
		LocalizedText holdToSkipText2 = this.HoldToSkipText

		holdToSkipText2.SetColor()
		UnityEngine.UI.Image holdToSkipImage5 = this.HoldToSkipImage
		System.Single m_FillAmount3 = holdToSkipImage5.m_FillAmount
		ProjectM.UI.StunVideoPlayer videoPlayer3 = this.VideoPlayer

		videoPlayer3.Stop()
		ulong local96 = 0

		System.Single deltaTime4 = UnityEngine.Time.deltaTime
		this._PreLoadTime = deltaTime4
		ulong local99 = 0

		System.Single deltaTime5 = UnityEngine.Time.deltaTime
		this._LoadTime = deltaTime5
		ProjectM.Auth.PlatformInitState _SteamInitializeState = this._SteamInitializeState

		if (_SteamInitializeState != 1)
            goto INSN_180C45D8B
        endif
		ulong local102 = 0

		ProjectM.ClientSettings clientSettings5 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient2 = clientSettings5.GameClient
		System.Boolean local105 = gameClient2.HasCompletedFirstStartup != holdToSkipImage3
		this._State = local105

		INSN_180C45D8B:

		if (gameClient2 > 6)
            goto INSN_180C45E2B
        endif
		local102 += clientSettings4
		LocalizedText errorMessageText = this.ErrorMessageText
		StunLocalization.LocalizationKey lK_SteamNotRunning = this.LK_SteamNotRunning

		errorMessageText.Set(lK_SteamNotRunning) //(LocalizationKey localizationKey)
		LocalizedText errorMessageText2 = this.ErrorMessageText
		LocalizedText errorMessageText3 = this.ErrorMessageText
		LocalizedText errorMessageText4 = this.ErrorMessageText
		LocalizedText errorMessageText5 = this.ErrorMessageText

		INSN_180C45E2B:
		LocalizedText errorMessageText6 = this.ErrorMessageText
		ProjectM.UI.SimpleStunButton acceptButtonAnalytics = this.AcceptButtonAnalytics
		UnityEngine.UI.ToggleGroup analyticsAgreementToggleGroup = this.AnalyticsAgreementToggleGroup

		System.Boolean boolean2 = analyticsAgreementToggleGroup.AnyTogglesOn()

		acceptButtonAnalytics.interactable = boolean2
		ProjectM.UI.SimpleStunButton acceptButtonNDA = this.AcceptButtonNDA
		UnityEngine.UI.Toggle ndaAgreementToggle_Tos = this.NdaAgreementToggle_Tos

		if (ndaAgreementToggle_Tos.m_IsOn == acceptButtonAnalytics)
            goto INSN_180C45EB2
        endif
		UnityEngine.UI.Toggle ndaAgreementToggle_PrivacyPolicy = this.NdaAgreementToggle_PrivacyPolicy
		System.Boolean m_IsOn = ndaAgreementToggle_PrivacyPolicy.m_IsOn

		INSN_180C45EB2:
		System.Boolean local130 = m_IsOn != False

		acceptButtonNDA.interactable = local130
		ulong local133 = 0

		ProjectM.StunAnalytics.Initialize()

		if (this._SteamInitializeState == 1)
            goto INSN_180C45EF9
        endif
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		this._State = 7

		INSN_180C45EF9:
		System.Int64 local136 = 512

		System.Int32 launchCommandLine = Steamworks.SteamApps.GetLaunchCommandLine(local3, local136) //(String& pszCommandLine, Int32 cubCommandLine)

		System.String string = System.String.Concat("Steam Launch CommandLine: ", local3) //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)

		ProjectM.Auth.SteamPlatformSystem/CommandLineData commandLineData = ProjectM.Auth.SteamPlatformSystem.ParseCommandLine()
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		  = commandLineData.
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		ulong local146 = 0
		  = local146.
		  = local146.
		  = local146.
		  = local146.
		  = local146.
		  = local146.
		  = local146.
		  = local146.
		  = local146.
		  = local146.
		  = local146.
		  = local146.
		  = local146.

		Stunlock.Network.ConnectAddress connectAddressPreferSDR = .GetConnectAddressPreferSDR()
		  = connectAddressPreferSDR.
		System.Byte byte0028 = connectAddressPreferSDR.Address.bytes.byte0028
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		  = connectAddressPreferSDR.
		ulong local166 = 0

		ProjectM.UI.GameHelper.LaunchGame()

		ProjectM.UI.GameHelper.LaunchPasswordProtectedGame()

		UnityEngine.Debug.LogException()
		. = 7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void .ctor()
		this.CinematicStartDelay = 1
		this.PreLoadTime = 0.5
		this.LoadTime = 0.5
		this._NdaScrollMaxValue = 2
		this.<WaitingForPlatformInit>k__BackingField = True

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void <Awake>b__53_0()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		UnityEngine.UI.Toggle analyticsAgreementToggle_Accept = this.AnalyticsAgreementToggle_Accept
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		System.Boolean m_IsOn = analyticsAgreementToggle_Accept.m_IsOn
		ulong local6 = 0
		gameClient.EnableGameAnalytics = m_IsOn

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient2 = clientSettings2.GameClient
		ulong local9 = 0
		gameClient2.HasCompletedFirstStartup = True

		ProjectM.ClientSettings clientSettings3 = ProjectM.SettingsManager.ClientSettings
		ulong local11 = 0
		System.String localPath = ProjectM.ClientSettings.LocalPath

		clientSettings3.SaveToPath(localPath, True, local11) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		this._State = 6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView
	System.Void <Awake>b__53_1()
		this._State = 4
		return


