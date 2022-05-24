Type: ServerDebugSettingsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugSettingsSystem
	ProjectM.ServerDebugSettings get_ServerDebugSettings()
		ProjectM.ServerDebugSettings _ServerDebugSettings = this._ServerDebugSettings
		return _ServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugSettingsSystem
	System.Void OnCreate()

		UnityEngine.Debug.Log("  ---- OnCreate: ServerDebugSettingsSystem") //(Object message)
		ProjectM.ServerDebugSettings serverDebugSettings = new ProjectM.ServerDebugSettings()
		serverDebugSettings.UseSunblockerChecksForFly = True
		ulong local3 = 0
		System.String defaultPath = ProjectM.ServerDebugSettings.DefaultPath

		serverDebugSettings..ctor(defaultPath, True, local3) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		this._ServerDebugSettings = serverDebugSettings
		ProjectM.ServerDebugSettings _ServerDebugSettings = this._ServerDebugSettings
		ulong local8 = 0
		System.String localPath = ProjectM.ServerDebugSettings.LocalPath

		_ServerDebugSettings.LoadFromFile(localPath, local8) //(String filePath, Boolean logIfFileDoesntExist)
		ProjectM.ServerDebugSettings _ServerDebugSettings2 = this._ServerDebugSettings
		_ServerDebugSettings2.<ReloadOnFileChanges>k__BackingField = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugSettingsSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugSettingsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugSettingsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


