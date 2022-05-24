Type: UIEntryPoint


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIEntryPoint
	System.Void Awake()

		UnityEngine.Debug.Log("Entering UIEntryPoint!") //(Object message)
		ulong local3 = 0

		System.String commandLine = System.Environment.CommandLine
		ulong local5 = 0

		System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()

		System.String string = System.String.Join("
        ", commandLineArgs) //(String separator, String[] value)

		System.String string2 = System.String.Concat("CommandLine: ", commandLine, "
        
        ", string) //(String str0, String str1, String str2, String str3)

		UnityEngine.Debug.Log(string2) //(Object message)

		UnityEngine.Debug.Log("This is a LIVE build! (debug ourput)") //(Object message)
		ulong local13 = 0

		System.String commandLine2 = System.Environment.CommandLine

		System.Boolean boolean = commandLine2.Contains(".clientreplay") //(String value)

		ProjectM.CompatibilityCLI.CheckIfCheckCompatibility()
		ulong local18 = 0

		if ( == local18)

		    System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		    if ( == local18)
		        ulong local20 = 0

		        ProjectM.GraphicsSettingsManager.InitializeGlobalSettings()
		        return
		    endif
            
		    ulong local21 = 0
		    System.Int32 1 = 1

		    UnityEngine.SceneManagement.SceneManager.LoadScene(1, local21) //(Int32 sceneBuildIndex, LoadSceneMode mode)
		    return
		endif
        

		UnityEngine.Application.Quit()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIEntryPoint
	System.Void ApplyStartupSettings()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIEntryPoint
	System.Void .ctor()

		base..ctor()
		return


