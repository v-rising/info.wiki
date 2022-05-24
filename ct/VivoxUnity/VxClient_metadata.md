Type: VivoxUnity.VxClient:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Nested Types:
		VivoxUnity.VxClient/HandleEventMessage

	Static Field: _instance
		Type: VivoxUnity.VxClient
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _pendingRequests
		Type: System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _nextRequestId
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _startCount
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: defaultRealm
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: tokenGen
		Type: VivoxUnity.VxTokenGen
		Offset in Defining Type: 0x30
		Has Default: False

	Field: EventMessageReceived
		Type: VivoxUnity.VxClient/HandleEventMessage
		Offset in Defining Type: 0x38
		Has Default: False

	Field: disposed
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_PlatformNotSupported:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x034AE6F0
		Ram Offset 0x1834af8f0
		Virtual Method Slot: 65535

	Method: get_Instance:
		Accessibility: Public
		Return Type: VivoxUnity.VxClient
		File Offset 0x034AE850
		Ram Offset 0x1834afa50
		Virtual Method Slot: 65535

	Method: get_Started:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x034AE970
		Ram Offset 0x1834afb70
		Virtual Method Slot: 65535

	Method: add_EventMessageReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034AE7B0
		Ram Offset 0x1834af9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.VxClient/HandleEventMessage
			Default Value: 
	Method: remove_EventMessageReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034AE980
		Ram Offset 0x1834afb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.VxClient/HandleEventMessage
			Default Value: 
	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034AE540
		Ram Offset 0x1834af740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: VivoxUnity.VivoxConfig
			Default Value: 
	Method: InternalStart:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x034AE220
		Ram Offset 0x1834af420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: vx_sdk_config_t
			Default Value: 
	Method: InstanceOnMainLoopRun:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x034ADE40
		Ram Offset 0x1834af040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: didWork
			Type: System.Boolean
			Default Value: 
	Method: Stop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034AE600
		Ram Offset 0x1834af800
		Virtual Method Slot: 65535

	Method: Cleanup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034AD910
		Ram Offset 0x1834aeb10
		Virtual Method Slot: 65535

	Method: BeginIssueRequest:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x034AD4C0
		Ram Offset 0x1834ae6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: request
			Type: vx_req_base_t
			Default Value: 
		Parameter 1:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndIssueRequest:
		Accessibility: Public
		Return Type: vx_resp_base_t
		File Offset 0x034ADB70
		Ram Offset 0x1834aed70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034ADAA0
		Ram Offset 0x1834aeca0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x034ADB10
		Ram Offset 0x1834aed10
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x034ADDD0
		Ram Offset 0x1834aefd0
		Virtual Method Slot: 1
