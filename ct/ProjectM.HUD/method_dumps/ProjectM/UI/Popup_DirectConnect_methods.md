Type: Popup_DirectConnect


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Single get_DiscoveyTime()
		ulong local1 = 0

		System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		return realtimeSinceStartup



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void Awake()
		TMPro.TMP_InputField serverInputField = this.ServerInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = serverInputField.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction..ctor(this, {'OnValueChange_ServerInputField' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged.AddListener(unityAction) //(UnityAction`1 call)
		ProjectM.UI.SimpleStunButton checkButton = this.CheckButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = checkButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'OnButtonClick_Check' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.SimpleStunButton cancelButton = this.CancelButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = cancelButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'OnButtonClick_Cancel' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.SimpleStunButton connectButton = this.ConnectButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = connectButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'OnButtonClick_Connect' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction4) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void Start()
		System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> list = new System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>()

		list..ctor(1) //(Int32 capacity)
		this._Servers = list
		ProjectM.Network.DiscoveryClient discoveryClient = new ProjectM.Network.DiscoveryClient()

		discoveryClient..ctor()
		this._DiscoveryClient = discoveryClient
		ulong local4 = 0

		System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()
		this._GameVersion = networkVersion
		this._DiscoveryResponseTime = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void OnShow()
		System.String empty = System.String.Empty

		System.String string = UnityEngine.PlayerPrefs.GetString("ConnectIP", empty) //(String key, String defaultValue)
		TMPro.TMP_InputField serverInputField = this.ServerInputField

		serverInputField.SetTextWithoutNotify(string) //(String input)

		this.CheckInput()
		TMPro.TMP_InputField serverInputField2 = this.ServerInputField

		serverInputField2.Select()
		TMPro.TMP_InputField serverInputField3 = this.ServerInputField

		serverInputField3.ActivateInputField()

		this.ClearServerInfo()
		LocalizedText messageText = this.MessageText

		messageText.ForceSet("") //(String text)
		ulong local13 = 0
		LocalizedText messageText2 = this.MessageText

		StunShared.UI.UIHelper.SetActive<LocalizedText>(messageText2, local13) //(T behaviour, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void Update()

		this.HandleDiscoveryInProgress()
		ulong local2 = 0

		if ( == local2)

		    if ( != local2)
		    endif
            
		    ulong local3 = 0

		    System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup

		    if ( != local2)

		        this.ClearServerInfo()
		        StunLocalization.LocalizationKey lC_ServerCheckTimeout = this.LC_ServerCheckTimeout
		        LocalizedText messageText = this.MessageText

		        StunShared.UI.UIHelper.SetActive<LocalizedText>(messageText, True) //(T behaviour, Boolean isActive)
		        LocalizedText messageText2 = this.MessageText

		        messageText2.Set(lC_ServerCheckTimeout) //(LocalizationKey localizationKey)
		        Stunlock.Fmod.FmodEvent serverNotFoundSound = this.ServerNotFoundSound

		        ProjectM.Audio.UIAudio.Play(serverNotFoundSound) //(FmodEvent fmodEvent)

		        UnityEngine.Debug.Log(" -- Server Discovery timed out!") //(Object message)
		    endif
            

		    if ( == local2)
                goto INSN_1827814B9
            endif

		    UnityEngine.Debug.Log(" -- Pre Connect Server Check timed out!") //(Object message)

		    INSN_1827814B9:
		    ulong local14 = 0
		    this._DiscoveryServerInfo = local14
		    this._DiscoveryServerInfo.has_value = local14
		    this._ConnectServerInfo = local14
		    this._ConnectServerInfo.has_value = local14
		    UnityEngine.RectTransform loadSpinner = this.LoadSpinner
		    ulong local16 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime
		    ulong local18 = 0
		    System.Single local19 = deltaTime * 180
		    ulong local20 = 0

		    loadSpinner.Rotate(local20, local18, local19) //(Single xAngle, Single yAngle, Single zAngle)
		    UnityEngine.UI.Image progressbar = this.Progressbar
		    System.Single local22 = realtimeSinceStartup / 10

		    progressbar.fillAmount = 1
		endif
        
		TMPro.TMP_InputField serverInputField = this.ServerInputField
		System.Boolean local25 =  == local2

		serverInputField.interactable = local25
		ProjectM.UI.SimpleStunButton checkButton = this.CheckButton
		ulong local29 = 0

		checkButton.interactable = local29
		ProjectM.UI.SimpleStunButton connectButton = this.ConnectButton
		System.Boolean _ValidInput = this._ValidInput

		connectButton.interactable = _ValidInput
		UnityEngine.RectTransform serverInfoNode = this.ServerInfoNode

		[instruction error - managed method being called is null]

		if ( != local2)
            goto INSN_1827815B4
        endif
		ulong local36 = 0

		INSN_1827815B4:
		ulong local37 = 0

		System.Single realtimeSinceStartup2 = UnityEngine.Time.realtimeSinceStartup

		if ( != local2)
            goto INSN_1827815DC
        endif

		if ( == local2)
            goto INSN_1827815F2
        endif

		INSN_1827815DC:
		ulong local39 = 0

		System.Single realtimeSinceStartup3 = UnityEngine.Time.realtimeSinceStartup

		INSN_1827815F2:
		UnityEngine.RectTransform loadSpinner2 = this.LoadSpinner

		StunShared.UI.UIHelper.SetActive(loadSpinner2, local36) //(RectTransform transform, Boolean isActive)
		UnityEngine.UI.Image progressbar2 = this.Progressbar

		UnityEngine.GameObject gameObject = progressbar2.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local2) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void HandleDiscoveryInProgress()
		ProjectM.Network.DiscoveryClient _DiscoveryClient = this._DiscoveryClient

		if (_DiscoveryClient != 0)

		    if ( == 0)

		        if ( != 0)
		        endif
                

		        _DiscoveryClient.Update()
		        System.Int64 local6 = 4

		        if ( != 0)
		            ProjectM.Network.DiscoveryClient _DiscoveryClient2 = this._DiscoveryClient

		            ProjectM.Network.ServerInfo value = .Value

		            System.Boolean boolean = _DiscoveryClient2.TryGetServer()

		            if (boolean != False)
		                System.Object[] local13 = new System.Object[value]

		                ProjectM.Network.ServerInfo value2 = .Value

		                if (value2 != 0)

		                    if (value2 == 0)
                                goto INSN_18277FD53
                            endif
		                endif
                        
		                local13[0] = value2

		                if (value2 == 0)
                            goto INSN_18277F2CB
                        endif

		                if (value2 == 0)
                            goto INSN_18277FD73
                        endif

		                INSN_18277F2CB:
		                local13[1] = value2

		                if (value2 == 0)
                            goto INSN_18277F323
                        endif

		                if (value2 == 0)
                            goto INSN_18277FD93
                        endif

		                INSN_18277F323:
		                local13[2] = value2

		                if (value2 == 0)
                            goto INSN_18277F37B
                        endif

		                if (value2 == 0)
                            goto INSN_18277FDB3
                        endif

		                INSN_18277F37B:
		                local13[3] = value2

		                if (constant53 == 0)
                            goto INSN_18277F3CD
                        endif

		                if (constant53 == 0)
                            goto INSN_18277FDD3
                        endif

		                INSN_18277F3CD:
		                local13[4] = constant53

		                if (constant53 == 0)
                            goto INSN_18277F427
                        endif

		                if (constant53 == 0)
                            goto INSN_18277FDF3
                        endif

		                INSN_18277F427:
		                local13[5] = constant53

		                if (constant53 == 0)
                            goto INSN_18277F481
                        endif

		                if (constant53 == 0)
                            goto INSN_18277FE13
                        endif

		                INSN_18277F481:
		                local13[6] = constant53

		                if (constant53 == 0)
                            goto INSN_18277F4D5
                        endif

		                if (constant53 == 0)
                            goto INSN_18277FE33
                        endif

		                INSN_18277F4D5:
		                local13[7] = constant53

		                if (local13.Length != 7)
                            goto INSN_18277F500
                        endif

		                if (constant53 == 0)
                            goto INSN_18277F586
                        endif

		                if (constant53 == 0)
                            goto INSN_18277FE53
                        endif

		                INSN_18277F586:
		                local13[8] = constant53

		                System.String string = System.String.Format(" -- [Found Server] IPEndPoint: {0}, Address: {1}, Port: {2}, Latency: {3}, GameVersion: {4}, Users: {5}/{6}, Day: {7}, ServerName: {8}", local13) //(String format, Object[] args)

		                UnityEngine.Debug.Log(string) //(Object message)

		                this.SetServerInfo()
		                TMPro.TMP_InputField serverInputField = this.ServerInputField
		                System.String m_Text = serverInputField.m_Text

		                UnityEngine.PlayerPrefs.SetString("ConnectIP", m_Text) //(String key, String value)
		                Stunlock.Fmod.FmodEvent serverFoundSound = this.ServerFoundSound

		                ProjectM.Audio.UIAudio.Play(serverFoundSound) //(FmodEvent fmodEvent)
		                ulong local29 = 0
		                ulong local30 = 0
		                this._DiscoveryServerInfo = local29
		                this._DiscoveryServerInfo.has_value = local29

		                System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		                this._DiscoveryResponseTime = realtimeSinceStartup
		            endif
                    

		            if ( == 0)
                        goto INSN_18277FCB9
                    endif
		            ProjectM.Network.DiscoveryClient _DiscoveryClient3 = this._DiscoveryClient

		            ProjectM.Network.ServerInfo value3 = .Value

		            System.Boolean boolean2 = _DiscoveryClient3.TryGetServer()

		            if (boolean2 == False)
                        goto INSN_18277FCB9
                    endif
		            System.Int64 local38 = 9
		            System.Object[] local39 = new System.Object[9]

		            ProjectM.Network.ServerInfo value4 = .Value

		            if (value4 == 0)
                        goto INSN_18277F751
                    endif

		            if (value4 == 0)
                        goto INSN_18277FE73
                    endif

		            INSN_18277F751:
		            local39[0] = value4

		            if (value4 == 0)
                        goto INSN_18277F78E
                    endif

		            if (value4 == 0)
                        goto INSN_18277FE99
                    endif

		            INSN_18277F78E:
		            local39[1] = value4

		            if (value4 == 0)
                        goto INSN_18277F7E6
                    endif

		            if (value4 == 0)
                        goto INSN_18277FEB9
                    endif

		            INSN_18277F7E6:
		            local39[2] = value4

		            if (value4 == 0)
                        goto INSN_18277F83E
                    endif

		            if (value4 == 0)
                        goto INSN_18277FED9
                    endif

		            INSN_18277F83E:
		            local39[3] = value4

		            if (constant132 == 0)
                        goto INSN_18277F890
                    endif

		            if (constant132 == 0)
                        goto INSN_18277FEF9
                    endif

		            INSN_18277F890:
		            local39[4] = constant132

		            if (constant132 == 0)
                        goto INSN_18277F8EA
                    endif

		            if (constant132 == 0)
                        goto INSN_18277FF19
                    endif

		            INSN_18277F8EA:
		            local39[5] = constant132

		            if (constant132 == 0)
                        goto INSN_18277F944
                    endif

		            if (constant132 == 0)
                        goto INSN_18277FF39
                    endif

		            INSN_18277F944:
		            local39[6] = constant132

		            if (constant132 == 0)
                        goto INSN_18277F998
                    endif

		            if (constant132 == 0)
                        goto INSN_18277FF59
                    endif

		            INSN_18277F998:
		            local39[7] = constant132

		            if (local39.Length != 7)
                        goto INSN_18277F9C0
                    endif

		            if (constant132 == 0)
                        goto INSN_18277FA46
                    endif

		            if (constant132 == 0)
                        goto INSN_18277FF79
                    endif

		            INSN_18277FA46:
		            local39[8] = constant132

		            System.String string2 = System.String.Format(" -- [Found Server] IPEndPoint: {0}, Address: {1}, Port: {2}, Latency: {3}, GameVersion: {4}, Users: {5}/{6}, Day: {7}, ServerName: {8}", local39) //(String format, Object[] args)

		            UnityEngine.Debug.Log(string2) //(Object message)

		            this.SetServerInfo()
		            TMPro.TMP_InputField serverInputField2 = this.ServerInputField
		            System.String m_Text2 = serverInputField2.m_Text

		            UnityEngine.PlayerPrefs.SetString("ConnectIP", m_Text2) //(String key, String value)
		            Stunlock.Fmod.FmodEvent serverFoundSound2 = this.ServerFoundSound

		            ProjectM.Audio.UIAudio.Play(serverFoundSound2) //(FmodEvent fmodEvent)
		            ulong local55 = 0
		            ulong local56 = 0
		            this._ConnectServerInfo = local55
		            this._ConnectServerInfo.has_value = local55

		            System.Single realtimeSinceStartup2 = UnityEngine.Time.realtimeSinceStartup
		            this._DiscoveryResponseTime = realtimeSinceStartup2

		            UnityEngine.Debug.Log(" ---- GOT CHECK/PING REPLY FROM SERVER AGAIN! READY TO TRY TO CONNECT!") //(Object message)

		            System.Boolean boolean3 = System.Net.IPAddress.TryParse()

		            if (boolean3 == False)
                        goto INSN_18277FCEB
                    endif
		            System.Int32 _GameVersion = this._GameVersion

		            if ( != _GameVersion)
                        goto INSN_18277FCE3
                    endif

		            UnityEngine.Debug.Log(" ----   PRE CONNECT CHECKS PASSED! Handing off to LaunchGame!") //(Object message)

		            Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		              = connectAddress.

		            ProjectM.UI.GameHelper.LaunchGame()

		            INSN_18277FCB9:
		        endif
                
		        return

		        INSN_18277FCE3:

		        INSN_18277FCEB:

		        System.String string3 = System.String.Format("-- TryConnectError: {0}", local75) //(String format, Object arg0)

		        UnityEngine.Debug.Log(string3) //(Object message)
		        throw new System.NullReferenceException()

		        INSN_18277FD53:

		        INSN_18277FD73:

		        INSN_18277FD93:

		        INSN_18277FDB3:

		        INSN_18277FDD3:

		        INSN_18277FDF3:

		        INSN_18277FE13:

		        INSN_18277FE33:

		        INSN_18277FE53:

		        INSN_18277FE73:

		        INSN_18277FE99:

		        INSN_18277FEB9:

		        INSN_18277FED9:

		        INSN_18277FEF9:

		        INSN_18277FF19:

		        INSN_18277FF39:

		        INSN_18277FF59:

		        INSN_18277FF79:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Boolean TryConnectToServer(ProjectM.Network.ServerDiscoveryData server, ProjectM.UI.Popup_DirectConnect/TryConnectError& status)

		System.Boolean boolean = System.Net.IPAddress.TryParse()

		if (boolean != False)
		    System.Int32 _GameVersion = this._GameVersion

		    if ( == _GameVersion)

		        UnityEngine.Debug.Log(" ----   PRE CONNECT CHECKS PASSED! Handing off to LaunchGame!") //(Object message)

		        Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		          = connectAddress.

		        ProjectM.UI.GameHelper.LaunchGame()
		    else
		    else
		    endif
            
		    ulong local13 = 0
		endif
        
		return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void OnValueChange_ServerInputField(System.String val)

		this.ClearServerInfo()

		this.CheckInput()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void FocusInputField()
		TMPro.TMP_InputField serverInputField = this.ServerInputField

		serverInputField.Select()
		TMPro.TMP_InputField serverInputField2 = this.ServerInputField

		serverInputField2.ActivateInputField()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Boolean HasValidServer()

		if (this._FoundServer == 0)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Int32 _GameVersion = this._GameVersion
		System.Boolean local3 =  == _GameVersion
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Boolean HasServer()
		ProjectM.Network.ServerDiscoveryData _FoundServer = this._FoundServer
		return _FoundServer



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void CheckInput()
		TMPro.TMP_InputField serverInputField = this.ServerInputField
		ulong local2 = 0
		System.String m_Text = serverInputField.m_Text

		System.Boolean boolean = this.TryGetServerAddressAndPort(m_Text, local2, local2) //(String input, String& host, Int32& port)
		this._ValidInput = boolean

		if (boolean == False)

		    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(m_Text) //(String value)

		    if (isNullOrWhiteSpace == False)

		        System.Boolean boolean2 = System.UInt64.TryParse(m_Text, local2) //(String s, UInt64& result)

		        if (boolean2 != False)

		            if (0 != local2)
		                System.Boolean local9 = local2 != 0
		            else
		                ulong local10 = 0
		            endif
                    
		            this._ValidInput = local10
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Boolean TryGetPlatformId(System.String input, System.UInt64& platformId)

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(input) //(String value)

		if (isNullOrWhiteSpace == False)

		    System.Boolean boolean = System.UInt64.TryParse(input, local3) //(String s, UInt64& result)

		    if (boolean != False)
		        platformId.m_value = local3

		        if (0x140000000000000 == local3)
                    goto INSN_1827810FA
                endif
		        System.Boolean local8 = local3 != 0x140000000000000
		        return local8
		    endif
            

		    INSN_1827810FA:
		    ulong local9 = 0
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Boolean TryGetServerAddressAndPort(System.String input, System.String& host, System.Int32& port)
		ulong local4 = 0
		host. = local4
		port.m_value = local4

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(input) //(String value)

		if (isNullOrWhiteSpace == False)

		    System.String string = input.Trim()
		    System.Int32 1 = 1
		    System.Char[] local10 = new System.Char[0]
		    local10[0] = 58

		    System.String[] stringArray = string.Split(local10) //(Char[] separator)
		    System.Int32 length = stringArray.Length
		    System.String local14 = stringArray[0]

		    System.Boolean boolean = System.Net.IPAddress.TryParse(local14, local4) //(String ipString, IPAddress& address)

		    if (boolean != False)
		        System.String local17 = stringArray[0]
		        host. = local17

		        System.Boolean isNullOrWhiteSpace2 = System.String.IsNullOrWhiteSpace()

		        if (isNullOrWhiteSpace2 == False)
		            port.m_value = 0x2694
		            return True

		            System.Boolean isNullOrWhiteSpace3 = System.String.IsNullOrWhiteSpace()

		            if (isNullOrWhiteSpace3 == False)

		                System.Boolean boolean2 = System.UInt16.TryParse()

		                if (boolean2 != False)

		                    if (local4 != 0)
		                        port.m_value = local4
		                        return True
		                    endif
                            
		                    ulong local24 = 0
		                    return local24
		                    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void OnButtonClick_Check()

		this.SendDiscovery()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void OnButtonClick_Cancel()

		System.Type componentType = base.ComponentType
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void OnButtonClick_Connect()
		TMPro.TMP_InputField serverInputField = this.ServerInputField
		ulong local2 = 0
		System.String m_Text = serverInputField.m_Text

		System.Boolean boolean = this.TryGetServerAddressAndPort()

		if (boolean != False)

		    System.Boolean boolean2 = System.Net.IPAddress.TryParse()

		    if (boolean2 != False)

		        UnityEngine.Debug.Log("PRE CONNECT CHECKS PASSED for IPv4 ConnectAddress! Handing off to LaunchGame!") //(Object message)

		        Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		          = connectAddress.

		        ProjectM.UI.GameHelper.LaunchGame()
		        return
		    endif
            
		    ulong local15 = 0

		    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(m_Text) //(String value)

		    if (isNullOrWhiteSpace == False)

		        System.Boolean boolean3 = System.UInt64.TryParse(m_Text, local15) //(String s, UInt64& result)

		        if (boolean3 != False)

		            if (0x140000000000000 != m_Text)

		                if (m_Text != 0x140000000000000)

		                    UnityEngine.Debug.Log("PRE CONNECT CHECKS PASSED for SteamP2P ConnectAddress! Handing off to LaunchGame!") //(Object message)

		                    Stunlock.Network.ConnectAddress connectAddress2 = Stunlock.Network.ConnectAddress.CreateSteamP2P()
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Boolean TryConnectToServer(System.UInt64 platformId, ProjectM.UI.Popup_DirectConnect/TryConnectError& status)

		UnityEngine.Debug.Log("PRE CONNECT CHECKS PASSED for SteamP2P ConnectAddress! Handing off to LaunchGame!") //(Object message)
		ulong local5 = 0

		Stunlock.Network.ConnectAddress connectAddress = Stunlock.Network.ConnectAddress.CreateSteamP2P()
		  = connectAddress.
		System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		ProjectM.UI.GameHelper.LaunchGame()
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Boolean TryConnectToServerIpv4(System.String address, System.Int32 port, ProjectM.UI.Popup_DirectConnect/TryConnectError& status)

		System.Boolean boolean = System.Net.IPAddress.TryParse()

		if (boolean != False)

		    UnityEngine.Debug.Log("PRE CONNECT CHECKS PASSED for IPv4 ConnectAddress! Handing off to LaunchGame!") //(Object message)
		    ulong local9 = 0

		    Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		      = connectAddress.
		    System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		    ProjectM.UI.GameHelper.LaunchGame()
		else
		    ulong local16 = 0
		endif
        
		return local16



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void OnButtonClick_Connect_old()

		if (this._FoundServer != 0)
		    System.Int32 _GameVersion = this._GameVersion

		    if ( == _GameVersion)
		        System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _Servers = this._Servers

		        _Servers.Clear()
		        System.String address = this._FoundServer.Address

		        System.Boolean boolean = ProjectM.Network.ServerInfo.TryCreate()

		        if (boolean != False)
		            System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _Servers2 = this._Servers

		            _Servers2.Add()
		            ProjectM.Network.DiscoveryClient _DiscoveryClient = this._DiscoveryClient
		            ulong local10 = 0

		            _DiscoveryClient.SendDiscoveryMessages()
		            ulong local16 = 0

		            System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		            ulong local18 = 0
		            this._DiscoveryStartTime = realtimeSinceStartup
		            this._DiscoveryServerInfo = local18
		            this._DiscoveryServerInfo.has_value = local18

		            ..ctor(local1) //(T value)
		            this._ConnectServerInfo = local18
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void SendDiscovery()
		TMPro.TMP_InputField serverInputField = this.ServerInputField
		ulong local2 = 0
		System.String m_Text = serverInputField.m_Text

		System.Boolean boolean = this.TryGetServerAddressAndPort(m_Text, local2, local2) //(String input, String& host, Int32& port)

		if (boolean != False)
		    System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _Servers = this._Servers

		    _Servers.Clear()

		    System.Boolean boolean2 = ProjectM.Network.ServerInfo.TryCreate(local2, local2, local2) //(String ip, Int32 port, ServerInfo& output)

		    if (boolean2 != False)
		        System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _Servers2 = this._Servers

		        _Servers2.Add(local2) //(T item)
		        ProjectM.Network.DiscoveryClient _DiscoveryClient = this._DiscoveryClient
		        ulong local10 = 0

		        _DiscoveryClient.SendDiscoveryMessages()
		        ulong local16 = 0

		        ..ctor(local2) //(T value)
		        this._DiscoveryServerInfo = local16
		        ulong local18 = 0
		        ulong local19 = 0
		        this._ConnectServerInfo = local18
		        this._ConnectServerInfo.has_value = local18

		        System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		        this._DiscoveryStartTime = realtimeSinceStartup

		        this.ClearServerInfo()

		        this.ClearMessage()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void ClearMessage()
		LocalizedText messageText = this.MessageText

		messageText.ForceSet("") //(String text)
		ulong local3 = 0
		LocalizedText messageText2 = this.MessageText

		StunShared.UI.UIHelper.SetActive<LocalizedText>(messageText2, local3) //(T behaviour, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void SetMessage(StunLocalization.LocalizationKey key)
		LocalizedText messageText = this.MessageText

		StunShared.UI.UIHelper.SetActive<LocalizedText>(messageText, True) //(T behaviour, Boolean isActive)
		LocalizedText messageText2 = this.MessageText

		messageText2.Set()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void ClearServerInfo()
		TMPro.TMP_Text serverName = this.ServerName

		serverName.text = ""
		TMPro.TMP_Text serverUsers = this.ServerUsers

		serverUsers.text = ""
		TMPro.TMP_Text serverDay = this.ServerDay

		serverDay.text = ""
		TMPro.TMP_Text serverVersion = this.ServerVersion

		serverVersion.text = ""
		UnityEngine.RectTransform serverInfoNode = this.ServerInfoNode
		ulong local7 = 0

		StunShared.UI.UIHelper.SetActive(serverInfoNode, local7) //(RectTransform transform, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void SetServerInfo(ProjectM.Network.ServerDiscoveryData serverData)
		UnityEngine.RectTransform serverInfoNode = this.ServerInfoNode

		StunShared.UI.UIHelper.SetActive(serverInfoNode, True) //(RectTransform transform, Boolean isActive)
		TMPro.TMP_Text serverName = this.ServerName

		System.String string = .ToString()

		serverName.text = string
		TMPro.TMP_Text serverUsers = this.ServerUsers

		System.String string2 = System.String.Format("{0}/{1}", string, string) //(String format, Object arg0, Object arg1)

		serverUsers.text = string2
		TMPro.TMP_Text serverDay = this.ServerDay

		System.String string3 = System.String.Format("{0}", string2) //(String format, Object arg0)

		serverDay.text = string3
		TMPro.TMP_Text serverVersion = this.ServerVersion

		System.String string4 = System.String.Format()

		serverVersion.text = string4
		TMPro.TMP_Text serverUsers2 = this.ServerUsers
		UnityEngine.Color errorColor = this.ErrorColor

		serverUsers2.color = errorColor
		TMPro.TMP_Text serverVersion2 = this.ServerVersion

		if (this._FoundServer != 0)
		    System.Int32 _GameVersion = this._GameVersion

		    if ( == _GameVersion)
		    else
		        UnityEngine.Color errorColor2 = this.ErrorColor
		    endif
            

		    serverVersion2.color = errorColor2
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputDown = inputState.IsInputDown(0x40000000) //(InputFlag flag)

		if (isInputDown != False)

		    this.Close()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_DirectConnect
	System.Void .ctor()

		base..ctor()
		return


