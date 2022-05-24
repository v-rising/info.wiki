Type: GameDataSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSettings
	System.Void .ctor()
		this.UseSubscenesForUI = True
		ulong local1 = 0
		System.String defaultPath = ProjectM.GameDataSettings.DefaultPath

		base..ctor(defaultPath, True, local1) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSettings
	static System.Void .cctor()
		System.String gameSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(gameSettingsDefaultFolder, "GameDataSettings") //(String path1, String path2)
		ProjectM.GameDataSettings.DefaultPath = string
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.String string2 = System.IO.Path.Combine(gameSettingsLocalFolder, "GameDataSettings") //(String path1, String path2)
		 += 8
		ProjectM.GameDataSettings.DefaultPath = string2


