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
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0198D570
		Ram Offset 0x18198e170
		Virtual Method Slot: 65535

	Method: get_Instance:
		Accessibility: Public
		Return Type: VivoxUnity.VxClient
		File Offset 0x0198D6D0
		Ram Offset 0x18198e2d0
		Virtual Method Slot: 65535

	Method: get_Started:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0198D7F0
		Ram Offset 0x18198e3f0
		Virtual Method Slot: 65535

	Method: add_EventMessageReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198D630
		Ram Offset 0x18198e230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.VxClient/HandleEventMessage
			Default Value: 
	Method: remove_EventMessageReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198D800
		Ram Offset 0x18198e400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.VxClient/HandleEventMessage
			Default Value: 
	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198D3C0
		Ram Offset 0x18198dfc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: VivoxUnity.VivoxConfig
			Default Value: 
	Method: InternalStart:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0198D0A0
		Ram Offset 0x18198dca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: vx_sdk_config_t
			Default Value: 
	Method: InstanceOnMainLoopRun:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0198CCC0
		Ram Offset 0x18198d8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: didWork
			Type: System.Boolean
			Default Value: 
	Method: Stop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198D480
		Ram Offset 0x18198e080
		Virtual Method Slot: 65535

	Method: Cleanup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198C790
		Ram Offset 0x18198d390
		Virtual Method Slot: 65535

	Method: BeginIssueRequest:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x0198C340
		Ram Offset 0x18198cf40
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
		File Offset 0x0198C9F0
		Ram Offset 0x18198d5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198C920
		Ram Offset 0x18198d520
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0198C990
		Ram Offset 0x18198d590
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0198CC50
		Ram Offset 0x18198d850
		Virtual Method Slot: 1
