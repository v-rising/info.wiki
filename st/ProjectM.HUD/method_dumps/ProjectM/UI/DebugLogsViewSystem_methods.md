Type: DebugLogsViewSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugLogsViewSystem
	System.Void OnUpdate()

		ProjectM.ServerDebugLogs singleton = .GetSingleton<ProjectM.ServerDebugLogs>()
		this.ServerDebugLogs = constant7
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugLogsViewSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugLogsViewSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerDebugLogs>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerDebugLogs_38 = constant12
		return
		throw new System.NullReferenceException()


