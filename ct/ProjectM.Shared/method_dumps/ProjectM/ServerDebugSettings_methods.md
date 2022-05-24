Type: ServerDebugSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugSettings
	System.Void .ctor()
		this.UseSunblockerChecksForFly = True
		ulong local1 = 0
		System.String defaultPath = ProjectM.ServerDebugSettings.DefaultPath

		base..ctor(defaultPath, True, local1) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugSettings
	static System.Void .cctor()
		System.String gameSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(gameSettingsDefaultFolder, "ServerDebugSettings") //(String path1, String path2)
		ProjectM.ServerDebugSettings.DefaultPath = string
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.String string2 = System.IO.Path.Combine(gameSettingsLocalFolder, "ServerDebugSettings") //(String path1, String path2)
		 += 8
		ProjectM.ServerDebugSettings.DefaultPath = string2


