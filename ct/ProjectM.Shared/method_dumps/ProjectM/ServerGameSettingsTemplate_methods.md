Type: ServerGameSettingsTemplate


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsTemplate
	System.Void .ctor()
		ulong local1 = 0
		ulong local3 = 0
		ulong local4 = 0

		base..ctor(local4, local3, local1) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsTemplate
	System.Void .ctor(System.String path)
		ulong local2 = 0

		base..ctor(path, True, local2) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsTemplate
	System.Void .ctor(System.String name, System.String description, ProjectM.ServerGameSettings settings)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		base..ctor(local7, local6, local5) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		this.Name = name
		this.Description = description
		this.Settings = settings


