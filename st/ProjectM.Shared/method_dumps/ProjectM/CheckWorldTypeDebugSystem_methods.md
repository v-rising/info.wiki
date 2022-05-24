Type: CheckWorldTypeDebugSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CheckWorldTypeDebugSystem
	System.Void OnUpdate()

		System.Boolean boolean = base.HasSingleton<ProjectM.WorldTypeSingleton>()

		if (boolean == False)

		    UnityEngine.Debug.LogError("WorldTypeSingleton does not exist.") //(Object message)
		    ulong local4 = 0

		    base.Enabled = local4
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckWorldTypeDebugSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckWorldTypeDebugSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


