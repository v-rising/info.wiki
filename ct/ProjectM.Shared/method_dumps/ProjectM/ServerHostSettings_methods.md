Type: ServerHostSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerHostSettings
	System.Void .ctor()

		if (constant1 == 0)
		endif
        
		this.Name = ""
		this.Description = ""
		this.Port = 9876
		this.QueryPort = 9877
		this.MaxConnectedUsers = 60
		this.MaxConnectedAdmins = 4
		this.ServerFps = 30
		this.AIUpdatesPerFrame = 200
		this.Password = ""
		this.Secure = True
		this.ServerBranch = ""
		this.GameSettingsPreset = ""
		this.SaveName = ""
		this.AutoSaveCount = 5
		this.AutoSaveInterval = 30
		this.LogAdminEvents = True
		this.AdminOnlyDebugEvents = True
		this.DisableDebugEvents = True
		this.NetworkVersionOverride = 18446744073709551615
		this.UseTeleportPlayersOutOfCollisionFix = True
		ProjectM.WebApiSettings webApiSettings = new ProjectM.WebApiSettings()

		webApiSettings..ctor()
		this.API = webApiSettings
		ulong local3 = 0
		System.String defaultPath = ProjectM.ServerHostSettings.DefaultPath

		base..ctor(defaultPath, True, local3) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerHostSettings
	System.Boolean HasPassword()
		System.String password = this.Password

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(password) //(String value)
		System.Boolean local4 = isNullOrWhiteSpace == False
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerHostSettings
	static System.Void .cctor()
		System.String gameSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(gameSettingsDefaultFolder, "ServerHostSettings") //(String path1, String path2)
		ProjectM.ServerHostSettings.DefaultPath = string
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.String string2 = System.IO.Path.Combine(gameSettingsLocalFolder, "ServerHostSettings") //(String path1, String path2)
		 += 8
		ProjectM.ServerHostSettings.DefaultPath = string2


