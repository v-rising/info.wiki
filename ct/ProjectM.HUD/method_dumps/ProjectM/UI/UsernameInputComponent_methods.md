Type: UsernameInputComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UsernameInputComponent
	System.Void Start()
		ulong local2 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		System.String userName = gameClient.UserName

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(userName) //(String value)

		if (isNullOrEmpty != False)
		    ProjectM.GameClientSettings gameClient2 = clientSettings.GameClient
		    ulong local9 = 0

		    System.String userName2 = System.Environment.UserName
		    gameClient2.UserName = userName2

		    UnityEngine.Debug.LogException()
		    ulong local13 = 0
		    System.String localPath = ProjectM.ClientSettings.LocalPath

		    clientSettings.SaveToPath(localPath, True, local13) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		endif
        
		TMPro.TMP_InputField userNameInputField = this.UserNameInputField
		ProjectM.GameClientSettings gameClient3 = clientSettings.GameClient
		System.String userName3 = gameClient3.UserName

		userNameInputField.text = userName3
		TMPro.TMP_InputField userNameInputField2 = this.UserNameInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = userNameInputField2.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction..ctor(this, {'nameChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged.AddListener(unityAction) //(UnityAction`1 call)
		TMPro.TMP_InputField userNameInputField3 = this.UserNameInputField
		TMPro.TMP_InputField/SelectionEvent m_OnDeselect = userNameInputField3.m_OnDeselect
		UnityEngine.Events.UnityAction`1<System.String> unityAction2 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction2..ctor(this, {'onDeselect' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnDeselect.AddListener(unityAction2) //(UnityAction`1 call)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UsernameInputComponent
	System.Void onDeselect(System.String name)
		System.Int32 m_stringLength = name.m_stringLength
		System.Int32 16 = 16

		System.Int32 int32 = System.Math.Min(m_stringLength, 16) //(Int32 val1, Int32 val2)
		ulong local7 = 0

		System.String string = name.Substring(local7, int32) //(Int32 startIndex, Int32 length)

		[instruction error - managed method being called is null]

		if (string != 0)
		    ulong local10 = 0

		    System.String userName = System.Environment.UserName

		    UnityEngine.Debug.LogException()

		    .text = userName

		    .SetTextWithoutNotify(userName) //(String input)
		    ulong local15 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		    gameClient.UserName = userName
		    ulong local19 = 0
		    System.Int64 local20 = 1
		    System.String localPath = ProjectM.ClientSettings.LocalPath

		    clientSettings.SaveToPath(localPath, local20, local19) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UsernameInputComponent
	System.Void nameChanged(System.String name)
		System.Int32 m_stringLength = name.m_stringLength
		System.Int32 16 = 16

		System.Int32 int32 = System.Math.Min(m_stringLength, 16) //(Int32 val1, Int32 val2)
		ulong local6 = 0

		System.String string = name.Substring(local6, int32) //(Int32 startIndex, Int32 length)
		TMPro.TMP_InputField userNameInputField = this.UserNameInputField

		userNameInputField.SetTextWithoutNotify(string) //(String input)
		ulong local10 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		gameClient.UserName = string
		ulong local13 = 0
		System.Int64 local14 = 1
		System.String localPath = ProjectM.ClientSettings.LocalPath

		clientSettings.SaveToPath(localPath, local14, local13) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UsernameInputComponent
	System.Void .ctor()

		base..ctor()
		return


