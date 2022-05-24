Type: BetaInformationPanel


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BetaInformationPanel
	System.Void Awake()
		UnityEngine.RectTransform rootTransform = this.RootTransform
		ulong local3 = 0

		StunShared.UI.UIHelper.SetActive(rootTransform, local3) //(RectTransform transform, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BetaInformationPanel
	System.Void Update()
		ulong local1 = 0
		ulong local2 = 0

		ProjectM.UI.ViewLocation currentView = ProjectM.UI.ViewManager.GetCurrentView()
		System.Boolean local4 = currentView == 2

		if (currentView == 2)
		    ulong local5 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient = clientSettings.GameClient

		    if (this._WebRequest == local1)
		        System.String betaInformationURL = gameClient.BetaInformationURL

		        System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(betaInformationURL) //(String value)

		        if (isNullOrWhiteSpace == False)

		            if ( != local1)

		                System.Single value = .Value
		                ulong local12 = 0

		                System.Single unscaledTime = UnityEngine.Time.unscaledTime
		            endif
                    

		            UnityEngine.Networking.UnityWebRequest unityWebRequest = UnityEngine.Networking.UnityWebRequest.Get(betaInformationURL) //(String uri)
		            this._WebRequest = unityWebRequest
		            UnityEngine.Networking.UnityWebRequest _WebRequest = this._WebRequest

		            UnityEngine.Networking.UnityWebRequestAsyncOperation unityWebRequestAsyncOperation = _WebRequest.SendWebRequest()
		        endif
                
		        UnityEngine.Networking.UnityWebRequest _WebRequest2 = this._WebRequest

		        if (_WebRequest2 == 0)
                    goto INSN_181CB00E4
                endif

		        UnityEngine.Networking.UnityWebRequest/Result result = _WebRequest2.result

		        if (result == 0)
                    goto INSN_181CB00E4
                endif
		        UnityEngine.Networking.UnityWebRequest _WebRequest3 = this._WebRequest

		        UnityEngine.Networking.UnityWebRequest/Result result2 = _WebRequest3.result
		        UnityEngine.Networking.UnityWebRequest _WebRequest4 = this._WebRequest

		        if (result2 == 1)
                    goto INSN_181CAFFC1
                endif

		        UnityEngine.Networking.UnityWebRequest/Result result3 = _WebRequest4.result
		        UnityEngine.Networking.UnityWebRequest _WebRequest5 = this._WebRequest

		        System.Int64 responseCode = _WebRequest5.responseCode

		        System.String string = System.String.Format("[BetaInformationRequest] Failed, Result: {0} ({1})", local28, local32) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.Log(string) //(Object message)

		        INSN_181CAFFC1:

		        System.String content = UnityEngine.Networking.DownloadHandlerBuffer.GetContent()

		        System.String string2 = System.String.Concat("[BetaInformationRequest] Received: ", content) //(String str0, String str1)

		        UnityEngine.Debug.Log(string2) //(Object message)

		        ProjectM.UI.BetaInformationData betaInformationData = Newtonsoft.Json.JsonConvert.DeserializeObject<ProjectM.UI.BetaInformationData>()
		        System.String text = betaInformationData.Text
		        ulong local43 = 0

		        ..ctor(content) //(T value)
		        this._BetaInformationData = constant55
		        this. = text
		        ulong local45 = 0
		        this._WebRequest = local1
		        ulong local46 = 0

		        System.Single unscaledTime2 = UnityEngine.Time.unscaledTime

		        local46..ctor(local45) //(T value)
		        this.NextRequestTime = local43
		    endif
            
		      = this.
		    UnityEngine.RectTransform rootTransform = this.RootTransform

		    [instruction error - managed method being called is null]

		    if ( == local4)
                goto INSN_181CB0425
            endif

		    T value2 = rootTransform.Value
		    ulong local51 = 0
		      = .

		    if (constant62 <= local51)
                goto INSN_181CB014F
            endif

		    T value3 = rootTransform.Value
		      = .

		    INSN_181CB014F:
		    UnityEngine.RectTransform rootTransform2 = this.RootTransform

		    rootTransform2.SetSizeWithCurrentAnchors()
		    TMPro.TMP_Text headerText = this.HeaderText

		    UnityEngine.Transform transform = headerText.transform

		    T value4 = headerText.Value
		      = .

		    [instruction error - managed method being called is null]
		    System.Boolean local61 = value4 == 0

		    StunShared.UI.UIHelper.SetActive(transform, local61) //(Transform transform, Boolean isActive)
		    TMPro.TMP_Text headerText2 = this.HeaderText

		    T value5 = transform.Value
		      = .

		    headerText2.set_text()
		    TMPro.TMP_Text descriptionText = this.DescriptionText

		    UnityEngine.Transform transform2 = descriptionText.transform

		    T value6 = descriptionText.Value
		      = .

		    [instruction error - managed method being called is null]
		    System.Boolean local70 = value6 == 0

		    StunShared.UI.UIHelper.SetActive(transform2, local70) //(Transform transform, Boolean isActive)
		    TMPro.TMP_Text descriptionText2 = this.DescriptionText

		    T value7 = transform2.Value
		      = .

		    descriptionText2.set_text()

		    T value8 = descriptionText2.Value
		      = .

		    System.Boolean boolean = System.DateTime.TryParse()

		    if (boolean != False)
                goto INSN_181CB02DF
            endif
		    ulong local77 = 0

		    INSN_181CB02DF:
		    ulong local78 = 0

		    System.DateTime utcNow = System.DateTime.UtcNow

		    System.Boolean boolean2 = System.DateTime.op_GreaterThan(local77, utcNow) //(DateTime t1, DateTime t2)
		    TMPro.TMP_Text timerText = this.TimerText

		    UnityEngine.Transform transform3 = timerText.transform

		    StunShared.UI.UIHelper.SetActive(transform3, boolean2) //(Transform transform, Boolean isActive)

		    if (boolean2 == False)
                goto INSN_181CB0425
            endif
		    ulong local86 = 0

		    System.DateTime utcNow2 = System.DateTime.UtcNow

		    System.TimeSpan timeSpan = System.DateTime.op_Subtraction()

		    System.Double totalDays = boolean2.TotalDays
		    TMPro.TMP_Text timerText2 = this.TimerText

		    System.String string3 = System.String.Format()

		    timerText2.text = string3

		    INSN_181CB0425:
		    return

		    System.String string4 = System.String.Format("Time until Session: {0} days, {1:hh\:mm\:ss}", string3, string3) //(String format, Object arg0, Object arg1)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BetaInformationPanel
	System.Void .ctor()

		base..ctor()
		return


