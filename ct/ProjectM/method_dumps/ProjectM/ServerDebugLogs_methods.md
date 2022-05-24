Type: ServerDebugLogs


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugLogs
	System.Void Initialize()
		ulong local1 = 0
		this.LogCount = local1
		this.ErrorCount = local1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugLogs
	static ProjectM.ServerDebugLogs GetData(Unity.Entities.ComponentSystemBase systemBase)

		if (il2cppMethodInfo != 0)

		    System.Boolean boolean = il2cppMethodInfo.HasSingleton<ProjectM.ServerDebugLogs>()

		    if (boolean != False)

		        ProjectM.ServerDebugLogs singleton = .GetSingleton<ProjectM.ServerDebugLogs>()
		        systemBase. = constant10
		        return systemBase
		    endif
            
		    ulong local3 = 0
		    systemBase. = local3
		    return systemBase


