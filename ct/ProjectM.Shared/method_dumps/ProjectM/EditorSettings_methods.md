Type: EditorSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.EditorSettings
	System.Void .ctor()
		this.CreateServer = True
		this.AutoConnect = True

		System.String string = System.String.Format("127.0.0.1:{0}", local2) //(String format, Object arg0)
		this.Address = string
		this.FallbackToLidgrenOnFailure = True
		this.AllowSkipAuth = True
		this.ConnectPassword = ""
		this.ClientCount = 1
		this.ApplicationConversionTarget = 1
		this.ClearTutorialObjectives = True
		this.SkipLoadingScreen = True
		this.AIDebugEnabled = True
		this.AIForceFrameSkip = 3
		ulong local5 = 0
		ulong local6 = 0
		System.String defaultPath = ProjectM.EditorSettings.DefaultPath

		base..ctor(defaultPath, local6, local5) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EditorSettings
	System.String get_ServerConnectAddress()
		System.String address = this.Address
		ulong local2 = 0

		if (this.UseLidgrenNetwork == local2)
		endif
        

		System.String string = System.String.Concat("Lidgren://", address) //(String str0, String str1)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.EditorSettings
	static System.Void .cctor()
		System.String editorSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.EditorSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(editorSettingsDefaultFolder, "EditorSettings") //(String path1, String path2)
		ProjectM.EditorSettings.DefaultPath = string
		System.String editorSettingsLocalFolder = ProjectM.Shared.SettingsConstants.EditorSettingsLocalFolder

		System.String string2 = System.IO.Path.Combine(editorSettingsLocalFolder, "EditorSettings") //(String path1, String path2)
		 += 8
		ProjectM.EditorSettings.DefaultPath = string2


