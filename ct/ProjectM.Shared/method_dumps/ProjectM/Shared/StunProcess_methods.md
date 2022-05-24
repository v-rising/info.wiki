Type: StunProcess


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess
	static ProjectM.Shared.StunProcess GetProcessById(System.UInt32 processId)
		ProjectM.Shared.StunProcess_PInvoke stunProcess_PInvoke = new ProjectM.Shared.StunProcess_PInvoke()

		stunProcess_PInvoke..ctor()
		stunProcess_PInvoke._ProcessID = processId
		stunProcess_PInvoke._ProcessHandle = constant8
		return stunProcess_PInvoke



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess
	System.Void .ctor()

		base..ctor()
		return


