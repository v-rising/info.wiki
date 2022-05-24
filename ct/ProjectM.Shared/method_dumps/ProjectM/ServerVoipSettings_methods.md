Type: ServerVoipSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerVoipSettings
	System.Void .ctor()
		this.VOIPIssuer = ""
		this.VOIPSecret = ""
		this.VOIPAppUserId = ""
		this.VOIPAppUserPwd = ""
		this.VOIPVivoxDomain = ""
		this.VOIPAPIEndpoint = ""
		this.VOIPConversationalDistance = 5
		this.VOIPAudibleDistance = 25
		this.VOIPFadeIntensity = 1
		ulong local1 = 0
		System.String defaultPath = ProjectM.ServerVoipSettings.DefaultPath

		base..ctor(defaultPath, True, local1) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerVoipSettings
	static System.Void .cctor()
		System.String gameSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(gameSettingsDefaultFolder, "ServerVoipSettings") //(String path1, String path2)
		ProjectM.ServerVoipSettings.DefaultPath = string
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.String string2 = System.IO.Path.Combine(gameSettingsLocalFolder, "ServerVoipSettings") //(String path1, String path2)
		 += 8
		ProjectM.ServerVoipSettings.DefaultPath = string2


