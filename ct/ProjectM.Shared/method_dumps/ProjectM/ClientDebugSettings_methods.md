Type: ClientDebugSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientDebugSettings
	System.Void .ctor()
		this.EnableLineOfSight = True
		ulong local1 = 0
		System.String defaultPath = ProjectM.ClientDebugSettings.DefaultPath

		base..ctor(defaultPath, True, local1) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientDebugSettings
	static System.Void .cctor()
		System.String gameSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(gameSettingsDefaultFolder, "ClientDebugSettings") //(String path1, String path2)
		ProjectM.ClientDebugSettings.DefaultPath = string
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.String string2 = System.IO.Path.Combine(gameSettingsLocalFolder, "ClientDebugSettings") //(String path1, String path2)
		 += 8
		ProjectM.ClientDebugSettings.DefaultPath = string2


