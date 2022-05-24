Type: ClientDebugSettingsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientDebugSettingsSystem
	ProjectM.ClientDebugSettings get_ClientDebugSettings()
		ProjectM.ClientDebugSettings _ClientDebugSettings = this._ClientDebugSettings
		return _ClientDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientDebugSettingsSystem
	System.Void OnCreate()
		ProjectM.ClientDebugSettings clientDebugSettings = new ProjectM.ClientDebugSettings()
		clientDebugSettings.EnableLineOfSight = True
		ulong local2 = 0
		System.String defaultPath = ProjectM.ClientDebugSettings.DefaultPath

		clientDebugSettings..ctor(defaultPath, True, local2) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		this._ClientDebugSettings = clientDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientDebugSettingsSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientDebugSettingsSystem
	static System.Boolean TryGetSettings(ProjectM.ClientDebugSettings& settings)

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    System.Boolean isCreated = world.IsCreated

		    if (isCreated != False)

		        ProjectM.ClientDebugSettingsSystem existingSystem = world.GetExistingSystem<ProjectM.ClientDebugSettingsSystem>()

		        if (existingSystem != 0)
		            ProjectM.ClientDebugSettings _ClientDebugSettings = existingSystem._ClientDebugSettings
		            settings. = _ClientDebugSettings
		            return existingSystem
		        endif
                
		        ulong local8 = 0
		        return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientDebugSettingsSystem
	static System.Boolean TryGetSettings(Unity.Entities.World defaultWorld, ProjectM.ClientDebugSettings& settings)

		if (defaultWorld != 0)

		    System.Boolean isCreated = defaultWorld.IsCreated

		    if (isCreated != False)

		        ProjectM.ClientDebugSettingsSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.ClientDebugSettingsSystem>()

		        if (existingSystem != 0)
		            ProjectM.ClientDebugSettings _ClientDebugSettings = existingSystem._ClientDebugSettings
		            settings. = _ClientDebugSettings
		            return existingSystem
		        endif
                
		        ulong local7 = 0
		        return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientDebugSettingsSystem
	static System.Void Save()

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    System.Boolean isCreated = world.IsCreated

		    if (isCreated != False)

		        ProjectM.ClientDebugSettingsSystem existingSystem = world.GetExistingSystem<ProjectM.ClientDebugSettingsSystem>()

		        if (existingSystem != 0)
		            ProjectM.ClientDebugSettings _ClientDebugSettings = existingSystem._ClientDebugSettings
		            System.Boolean local8 = _ClientDebugSettings != 0

		            if (local8 != False)
		                ulong local9 = 0
		                System.String localPath = ProjectM.ClientDebugSettings.LocalPath

		                _ClientDebugSettings.SaveToPath(localPath, True, local9) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientDebugSettingsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientDebugSettingsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


