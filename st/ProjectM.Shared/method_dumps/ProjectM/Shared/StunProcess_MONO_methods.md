Type: StunProcess_MONO


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_MONO
	System.UInt32 get_ProcessId()
		System.Diagnostics.Process _Process = this._Process

		System.Int32 id = _Process.Id
		return id
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_MONO
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_MONO
	System.Void .ctor(System.Diagnostics.Process process)

		base..ctor()
		this._Process = process



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_MONO
	System.Void Dispose()
		System.Diagnostics.Process _Process = this._Process

		_Process.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_MONO
	System.Boolean HasProcessExited()
		System.Diagnostics.Process _Process = this._Process

		System.Boolean hasExited = _Process.HasExited
		return hasExited
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_MONO
	System.Void KillProcess()
		System.Diagnostics.Process _Process = this._Process

		_Process.Kill()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_MONO
	System.Void Start(System.String path, System.String arguments, System.String dir, System.Boolean hidden, System.Boolean redirectStandardInput)
		System.Diagnostics.ProcessStartInfo processStartInfo = new System.Diagnostics.ProcessStartInfo()

		processStartInfo..ctor()
		processStartInfo.redirectStandardInput = 0
		processStartInfo.useShellExecute = 0
		processStartInfo.fileName = path
		processStartInfo.arguments = arguments
		processStartInfo.directory = dir

		processStartInfo.set_WindowStyle()

		System.Diagnostics.Process process = System.Diagnostics.Process.Start(processStartInfo) //(ProcessStartInfo startInfo)
		this._Process = process
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_MONO
	System.Boolean WaitForExit(System.UInt32 waitMilliseconds)
		System.Diagnostics.Process _Process = this._Process

		System.Boolean boolean = _Process.WaitForExit(waitMilliseconds) //(Int32 milliseconds)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_MONO
	System.Void WriteLineStdIn(System.String text)
		System.Diagnostics.Process _Process = this._Process

		System.IO.StreamWriter standardInput = _Process.StandardInput

		standardInput.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_MONO
	static ProjectM.Shared.StunProcess GetProcessById(System.UInt32 processId)

		System.Diagnostics.Process processById = System.Diagnostics.Process.GetProcessById(processId) //(Int32 processId)
		ProjectM.Shared.StunProcess_MONO stunProcess_MONO = new ProjectM.Shared.StunProcess_MONO()

		stunProcess_MONO..ctor()
		stunProcess_MONO._Process = processById
		return stunProcess_MONO


