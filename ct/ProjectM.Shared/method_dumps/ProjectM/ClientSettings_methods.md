Type: ClientSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientSettings
	System.Void .ctor()
		ProjectM.GeneralSettings generalSettings = new ProjectM.GeneralSettings()

		generalSettings..ctor()
		this.General = generalSettings
		ProjectM.SoundSettings soundSettings = new ProjectM.SoundSettings()

		soundSettings..ctor()
		this.Sound = soundSettings
		ProjectM.InterfaceSettings interfaceSettings = new ProjectM.InterfaceSettings()

		interfaceSettings..ctor()
		this.Interface = interfaceSettings
		ProjectM.GameClientSettings gameClientSettings = new ProjectM.GameClientSettings()

		gameClientSettings..ctor()
		this.GameClient = gameClientSettings
		ProjectM.GraphicsSettings graphicsSettings = new ProjectM.GraphicsSettings()

		graphicsSettings..ctor()
		this.GraphicSettings = graphicsSettings
		ulong local11 = 0
		System.String defaultPath = ProjectM.ClientSettings.DefaultPath

		base..ctor(defaultPath, True, local11) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientSettings
	static System.Void .cctor()
		System.String gameSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(gameSettingsDefaultFolder, "ClientSettings") //(String path1, String path2)
		ProjectM.ClientSettings.DefaultPath = string
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.String string2 = System.IO.Path.Combine(gameSettingsLocalFolder, "ClientSettings") //(String path1, String path2)
		 += 8
		ProjectM.ClientSettings.DefaultPath = string2


