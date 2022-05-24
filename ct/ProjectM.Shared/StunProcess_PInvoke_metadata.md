Type: ProjectM.Shared.StunProcess_PInvoke:
	Base Class: 
		ProjectM.Shared.StunProcess

	Interfaces:

	Nested Types:
		ProjectM.Shared.StunProcess_PInvoke/SECURITY_ATTRIBUTES
		ProjectM.Shared.StunProcess_PInvoke/HANDLE_FLAGS
		ProjectM.Shared.StunProcess_PInvoke/ProcessAccessRights
		ProjectM.Shared.StunProcess_PInvoke/PROCESS_INFORMATION
		ProjectM.Shared.StunProcess_PInvoke/STARTUPINFO
		ProjectM.Shared.StunProcess_PInvoke/ShowWindowOptions
		ProjectM.Shared.StunProcess_PInvoke/STARTF
		ProjectM.Shared.StunProcess_PInvoke/ProcessCreationFlags
		ProjectM.Shared.StunProcess_PInvoke/SnapshotFlags
		ProjectM.Shared.StunProcess_PInvoke/PROCESSENTRY32

	Static Field: INFINITE
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4294967295

	Static Field: WAIT_ABANDONED
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 128

	Static Field: WAIT_OBJECT_0
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: WAIT_TIMEOUT
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 258

	Field: _StdInWritePipeHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _StdInReadPipeHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ProcessID
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ProcessHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Method: CreateProcessW:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x022C0680
		Ram Offset 0x1822c1880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lpApplicationName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: lpCommandLine
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: procSecAttrs
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: threadSecAttrs
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: bInheritHandles
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: dwCreationFlags
			Type: ProjectM.Shared.StunProcess_PInvoke/ProcessCreationFlags
			Default Value: 
		Parameter 6:
			Name: lpEnvironment
			Type: System.IntPtr
			Default Value: 
		Parameter 7:
			Name: lpCurrentDirectory
			Type: System.String
			Default Value: 
		Parameter 8:
			Name: lpStartupInfo
			Type: ProjectM.Shared.StunProcess_PInvoke/STARTUPINFO
			Default Value: 
		Parameter 9:
			Name: lpProcessInformation
			Type: ProjectM.Shared.StunProcess_PInvoke/PROCESS_INFORMATION
			Default Value: 
	Method: CloseHandle:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x022C04D0
		Ram Offset 0x1822c16d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hObject
			Type: System.IntPtr
			Default Value: 
	Method: TerminateProcess:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x022C15F0
		Ram Offset 0x1822c27f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: processHandle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: exitCode
			Type: System.UInt32
			Default Value: 
	Method: OpenProcess:
		Accessibility: Private
		Return Type: System.IntPtr
		File Offset 0x022C0E10
		Ram Offset 0x1822c2010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: access
			Type: ProjectM.Shared.StunProcess_PInvoke/ProcessAccessRights
			Default Value: 
		Parameter 1:
			Name: inherit
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: processId
			Type: System.UInt32
			Default Value: 
	Method: GetExitCodeProcess:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x022C09A0
		Ram Offset 0x1822c1ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hProcess
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: lpExitCode
			Type: System.UInt32
			Default Value: 
	Method: WaitForSingleObject:
		Accessibility: Private
		Return Type: System.UInt32
		File Offset 0x022C1870
		Ram Offset 0x1822c2a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hHandle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dwMilliseconds
			Type: System.UInt32
			Default Value: 
	Method: CreatePipe:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x022C0560
		Ram Offset 0x1822c1760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hReadPipe
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hWritePipe
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: lpPipeAttributes
			Type: ProjectM.Shared.StunProcess_PInvoke/SECURITY_ATTRIBUTES
			Default Value: 
		Parameter 3:
			Name: nSize
			Type: System.UInt32
			Default Value: 
	Method: SetHandleInformation:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x022C0EB0
		Ram Offset 0x1822c20b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hObject
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dwMask
			Type: ProjectM.Shared.StunProcess_PInvoke/HANDLE_FLAGS
			Default Value: 
		Parameter 2:
			Name: dwFlags
			Type: ProjectM.Shared.StunProcess_PInvoke/HANDLE_FLAGS
			Default Value: 
	Method: WriteFile:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x022C1900
		Ram Offset 0x1822c2b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hFile
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: lpBuffer
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: nNumberOfBytesToWrite
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: lpNumberOfBytesWritten
			Type: System.UInt32
			Default Value: 
		Parameter 4:
			Name: lpOverlapped
			Type: System.IntPtr
			Default Value: 
	Method: get_ProcessId:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 5

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022C1BF0
		Ram Offset 0x1822c2df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: processId
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: processHandle
			Type: System.IntPtr
			Default Value: 
	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C0F50
		Ram Offset 0x1822c2150
		Virtual Method Slot: 9

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: arguments
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: dir
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: hidden
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: redirectStandardInput
			Type: System.Boolean
			Default Value: 
	Method: GetProcessHandle:
		Accessibility: Private
		Return Type: System.IntPtr
		File Offset 0x022C0A40
		Ram Offset 0x1822c1c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: processID
			Type: System.UInt32
			Default Value: 
	Method: HasProcessExited:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022C0AD0
		Ram Offset 0x1822c1cd0
		Virtual Method Slot: 7

	Method: KillProcess:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C0B70
		Ram Offset 0x1822c1d70
		Virtual Method Slot: 8

	Method: WaitForExit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022C1690
		Ram Offset 0x1822c2890
		Virtual Method Slot: 10

		Parameter 0:
			Name: waitMilliseconds
			Type: System.UInt32
			Default Value: 
	Method: WriteLineStdIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C19D0
		Ram Offset 0x1822c2bd0
		Virtual Method Slot: 11

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C07B0
		Ram Offset 0x1822c19b0
		Virtual Method Slot: 6

	Method: GetProcessById:
		Accessibility: Public
		Return Type: ProjectM.Shared.StunProcess
		File Offset 0x022C01B0
		Ram Offset 0x1822c13b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: processId
			Type: System.UInt32
			Default Value: 