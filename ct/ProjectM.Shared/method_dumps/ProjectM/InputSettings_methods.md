Type: InputSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.InputSettings
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> list = new System.Collections.Generic.List`1<ProjectM.AnalogInputMapping>()

		list..ctor()
		this.AnalogInputMappings = list
		System.Collections.Generic.List`1<ProjectM.KeyInputMapping> list2 = new System.Collections.Generic.List`1<ProjectM.KeyInputMapping>()

		list2..ctor()
		this.KeyInputMappings = list2

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSettings
	System.Void .ctor(System.String path)
		System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> list = new System.Collections.Generic.List`1<ProjectM.AnalogInputMapping>()

		list..ctor()
		this.AnalogInputMappings = list
		System.Collections.Generic.List`1<ProjectM.KeyInputMapping> list2 = new System.Collections.Generic.List`1<ProjectM.KeyInputMapping>()

		list2..ctor()
		this.KeyInputMappings = list2
		ulong local4 = 0

		base..ctor(path, True, local4) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSettings
	static System.Void .cctor()
		System.String gameSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(gameSettingsDefaultFolder, "InputSettings") //(String path1, String path2)
		ProjectM.InputSettings.DefaultPath = string
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.String string2 = System.IO.Path.Combine(gameSettingsLocalFolder, "InputSettings") //(String path1, String path2)
		 += 8
		ProjectM.InputSettings.DefaultPath = string2


