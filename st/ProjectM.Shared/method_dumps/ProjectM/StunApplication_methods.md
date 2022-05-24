Type: StunApplication


	Generated Pseudocode:

	Declaring Type: ProjectM.StunApplication
	static System.String get_persistentDataPath()
		ulong local0 = 0
		ulong local1 = 0

		System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()

		System.Boolean boolean = ProjectM.Shared.CommandLineUtils.TryGetParameterString(commandLineArgs, "-persistentDataPath", local0, "") //(String[] commandLineArgs, String parameterName, String& parameterValue, String defaultValue)

		if (boolean == False)
		    ulong local4 = 0

		    System.String persistentDataPath = UnityEngine.Application.persistentDataPath
		else
		endif
        
		 += 8
		ProjectM.StunApplication._Initialized = local0
		System.String _PersistentDataPath = ProjectM.StunApplication._PersistentDataPath
		return _PersistentDataPath



	Generated Pseudocode:

	Declaring Type: ProjectM.StunApplication
	static System.Void CheckInit()
		ulong local0 = 0
		ulong local1 = 0

		System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()

		System.Boolean boolean = ProjectM.Shared.CommandLineUtils.TryGetParameterString(commandLineArgs, "-persistentDataPath", local0, "") //(String[] commandLineArgs, String parameterName, String& parameterValue, String defaultValue)

		if (boolean == False)
		    ulong local4 = 0

		    System.String persistentDataPath = UnityEngine.Application.persistentDataPath
		else
		endif
        
		 += 8
		ProjectM.StunApplication._Initialized = local0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunApplication
	static System.Void .cctor()


