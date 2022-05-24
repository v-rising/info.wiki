Type: VivoxUnity.Client:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Nested Types:
		VivoxUnity.Client/<>c__DisplayClass21_0
		VivoxUnity.Client/<>c

	Static Field: _nextHandle
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _loginSessions
		Type: VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.ILoginSession,VivoxUnity.Private.LoginSession>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _inputDevices
		Type: VivoxUnity.Private.AudioInputDevices
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _outputDevices
		Type: VivoxUnity.Private.AudioOutputDevices
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _serverUri
		Type: System.Uri
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _connectorHandle
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _pendingConnectorCreateRequests
		Type: System.Collections.Generic.Queue`1<System.IAsyncResult>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ttsIsInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_defaultRealm:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0348D5A0
		Ram Offset 0x18348e7a0
		Virtual Method Slot: 65535

	Method: set_defaultRealm:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348D5C0
		Ram Offset 0x18348e7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: CheckInitialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348C6F0
		Ram Offset 0x18348d8f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348D350
		Ram Offset 0x18348e550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverUri
			Type: System.Uri
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348CA70
		Ram Offset 0x18348dc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: VivoxUnity.VivoxConfig
			Default Value: 
	Method: BeginGetConnectorHandle:
		Accessibility: Assembly
		Return Type: System.IAsyncResult
		File Offset 0x0348C3B0
		Ram Offset 0x18348d5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: server
			Type: System.Uri
			Default Value: 
		Parameter 1:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndGetConnectorHandle:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x0348C7C0
		Ram Offset 0x18348d9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: RemoveLoginSession:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0348CBC0
		Ram Offset 0x18348ddc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountId
			Type: VivoxUnity.AccountId
			Default Value: 
	Method: Uninitialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348D120
		Ram Offset 0x18348e320
		Virtual Method Slot: 65535

	Method: Cleanup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348C750
		Ram Offset 0x18348d950
		Virtual Method Slot: 65535

	Method: GetLoginSession:
		Accessibility: Public
		Return Type: VivoxUnity.ILoginSession
		File Offset 0x0348C8A0
		Ram Offset 0x18348daa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountId
			Type: VivoxUnity.AccountId
			Default Value: 
	Method: get_Initialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0348D4C0
		Ram Offset 0x18348e6c0
		Virtual Method Slot: 65535

	Method: get_AudioInputDevices:
		Accessibility: Public
		Return Type: VivoxUnity.IAudioDevices
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_AudioOutputDevices:
		Accessibility: Public
		Return Type: VivoxUnity.IAudioDevices
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: System.IDisposable.Dispose:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348CD80
		Ram Offset 0x18348df80
		Virtual Method Slot: 4

	Method: RunOnce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348CC20
		Ram Offset 0x18348de20
		Virtual Method Slot: 65535

	Method: TTSShutdown:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0348CD90
		Ram Offset 0x18348df90
		Virtual Method Slot: 65535
