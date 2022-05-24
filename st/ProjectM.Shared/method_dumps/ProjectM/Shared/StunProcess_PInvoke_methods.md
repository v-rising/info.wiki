Type: StunProcess_PInvoke


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static System.Boolean CreateProcessW(System.String lpApplicationName, System.String lpCommandLine, System.IntPtr procSecAttrs, System.IntPtr threadSecAttrs, System.Boolean bInheritHandles, ProjectM.Shared.StunProcess_PInvoke/ProcessCreationFlags dwCreationFlags, System.IntPtr lpEnvironment, System.String lpCurrentDirectory, ProjectM.Shared.StunProcess_PInvoke/STARTUPINFO& lpStartupInfo, ProjectM.Shared.StunProcess_PInvoke/PROCESS_INFORMATION& lpProcessInformation)
		ulong local10 = 0
		. = 12
		. = 14
		System.Boolean local18 = constant14 != 0
		return local18



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static System.Boolean CloseHandle(System.IntPtr hObject)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static System.Boolean TerminateProcess(System.IntPtr processHandle, System.UInt32 exitCode)
		System.Boolean local10 = constant5 != 0
		return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static System.IntPtr OpenProcess(ProjectM.Shared.StunProcess_PInvoke/ProcessAccessRights access, System.Boolean inherit, System.UInt32 processId)
		System.UInt32 local3 = access.value__
		. = 12
		. = 11
		return constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static System.Boolean GetExitCodeProcess(System.IntPtr hProcess, System.UInt32& lpExitCode)
		System.Boolean local10 = constant5 != 0
		return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static System.UInt32 WaitForSingleObject(System.IntPtr hHandle, System.UInt32 dwMilliseconds)
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static System.Boolean CreatePipe(System.IntPtr& hReadPipe, System.IntPtr& hWritePipe, ProjectM.Shared.StunProcess_PInvoke/SECURITY_ATTRIBUTES& lpPipeAttributes, System.UInt32 nSize)
		. = 12
		. = 10
		ulong local8 = 0
		ulong local9 = 0
		System.Boolean local10 = local8 != 0
		lpPipeAttributes.nLength = local9
		return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static System.Boolean SetHandleInformation(System.IntPtr hObject, ProjectM.Shared.StunProcess_PInvoke/HANDLE_FLAGS dwMask, ProjectM.Shared.StunProcess_PInvoke/HANDLE_FLAGS dwFlags)
		System.UInt32 local3 = dwFlags.value__
		System.UInt32 local4 = dwMask.value__
		. = 12
		. = 20
		System.Boolean local9 = constant4 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static System.Boolean WriteFile(System.IntPtr hFile, System.Byte[] lpBuffer, System.UInt32 nNumberOfBytesToWrite, System.UInt32& lpNumberOfBytesWritten, System.IntPtr lpOverlapped)
		. = 12
		. = 9
		System.Boolean local9 = constant4 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	System.UInt32 get_ProcessId()
		System.UInt32 _ProcessID = this._ProcessID
		return _ProcessID



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	System.Void .ctor(System.UInt32 processId, System.IntPtr processHandle)

		base..ctor()
		this._ProcessID = processId
		this._ProcessHandle = processHandle
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	System.Void Start(System.String fileName, System.String arguments, System.String dir, System.Boolean hidden, System.Boolean redirectStandardInput)
		System.Int32 104 = 104
		ulong local7 = 0

		if ( != 0)

		    System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf<ProjectM.Shared.StunProcess_PInvoke/SECURITY_ATTRIBUTES>()
		    ulong local11 = 0

		    if (local11 == 0)
                goto INSN_180BDEA02
            endif
		    System.Int32 1 = 1
		endif
        
		System.Int32 104 = 104

		System.Int32 int322 = System.Runtime.InteropServices.Marshal.SizeOf<ProjectM.Shared.StunProcess_PInvoke/STARTUPINFO>()

		if ( == 0)
            goto INSN_180BDE71A
        endif

		INSN_180BDE71A:

		System.String string = System.String.Concat(fileName, " ", arguments) //(String str0, String str1, String str2)
		this._ProcessID = constant52
		this._ProcessHandle = constant52
		return
		this._ProcessID = 0
		this._ProcessHandle = 0
		ulong local28 = 0

		System.Int32 lastWin32Error = System.Runtime.InteropServices.Marshal.GetLastWin32Error()

		System.String string2 = System.String.Format()
		System.Exception exception = new System.Exception()

		exception..ctor(string2) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static System.IntPtr GetProcessHandle(System.UInt32 processID)
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	System.Boolean HasProcessExited()
		ulong local1 = 0
		return True
		System.Boolean local9 =  != 259
		return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	System.Void KillProcess()
		System.IntPtr _ProcessHandle = this._ProcessHandle
		ulong local3 = 0

		System.Boolean boolean = _ProcessHandle.Equals(local3) //(Object obj)

		if (boolean == False)
		    System.IntPtr _ProcessHandle2 = this._ProcessHandle

		    System.Boolean boolean2 = ProjectM.Shared.StunProcess_PInvoke.CloseHandle(_ProcessHandle2) //(IntPtr hObject)

		    if (boolean2 != False)
		        return
		    endif
            
		    ulong local18 = 0

		    System.Int32 lastWin32Error = System.Runtime.InteropServices.Marshal.GetLastWin32Error()

		    System.String string = System.String.Format()
		    System.Exception exception = new System.Exception()

		    exception..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	System.Boolean WaitForExit(System.UInt32 waitMilliseconds)
		System.IntPtr _ProcessHandle = this._ProcessHandle
		ulong local4 = 0

		System.Boolean boolean = _ProcessHandle.Equals(local4) //(Object obj)

		if (boolean == False)
		    ulong local15 = 0
		    return local15
		    return True
		endif
        

		System.String string = System.String.Format()
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	System.Void WriteLineStdIn(System.String text)
		ulong local2 = 0

		System.String newLine = System.Environment.NewLine

		System.Boolean boolean = text.EndsWith(newLine) //(String value)

		if (boolean == False)
		    ulong local7 = 0

		    System.String newLine2 = System.Environment.NewLine

		    System.String string = System.String.Concat(text, newLine2) //(String str0, String str1)
		endif
        
		ulong local11 = 0

		System.Text.Encoding aSCII = System.Text.Encoding.ASCII

		System.Byte[] bytes = aSCII.GetBytes(text) //(String s)
		System.Int32 length = bytes.Length
		return
		ulong local25 = 0

		System.Int32 lastWin32Error = System.Runtime.InteropServices.Marshal.GetLastWin32Error()

		System.String string2 = System.String.Format()
		System.Exception exception = new System.Exception()

		exception..ctor(string2) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	System.Void Dispose()
		System.IntPtr _StdInWritePipeHandle = this._StdInWritePipeHandle

		System.Boolean boolean = ProjectM.Shared.StunProcess_PInvoke.CloseHandle(_StdInWritePipeHandle) //(IntPtr hObject)

		if (boolean == False)
		    ulong local4 = 0

		    System.Int32 lastWin32Error = System.Runtime.InteropServices.Marshal.GetLastWin32Error()

		    System.String string = System.String.Format("CloseHandle error with error code: {0}", lastWin32Error) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		System.IntPtr _StdInReadPipeHandle = this._StdInReadPipeHandle

		System.Boolean boolean2 = ProjectM.Shared.StunProcess_PInvoke.CloseHandle(_StdInReadPipeHandle) //(IntPtr hObject)

		if (boolean2 != False)
            goto INSN_180BDDDEA
        endif
		ulong local12 = 0

		System.Int32 lastWin32Error2 = System.Runtime.InteropServices.Marshal.GetLastWin32Error()

		System.String string2 = System.String.Format("CloseHandle error with error code: {0}", lastWin32Error2) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string2) //(Object message)

		INSN_180BDDDEA:
		System.IntPtr _ProcessHandle = this._ProcessHandle

		System.Boolean boolean3 = ProjectM.Shared.StunProcess_PInvoke.CloseHandle(_ProcessHandle) //(IntPtr hObject)

		if (boolean3 != False)
            goto INSN_180BDDE75
        endif
		ulong local20 = 0

		System.Int32 lastWin32Error3 = System.Runtime.InteropServices.Marshal.GetLastWin32Error()

		System.String string3 = System.String.Format("CloseHandle error with error code: {0}", lastWin32Error3) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string3) //(Object message)

		INSN_180BDDE75:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.StunProcess_PInvoke
	static ProjectM.Shared.StunProcess GetProcessById(System.UInt32 processId)
		ProjectM.Shared.StunProcess_PInvoke stunProcess_PInvoke = new ProjectM.Shared.StunProcess_PInvoke()

		stunProcess_PInvoke..ctor()
		stunProcess_PInvoke._ProcessID = processId
		stunProcess_PInvoke._ProcessHandle = constant8
		return stunProcess_PInvoke


