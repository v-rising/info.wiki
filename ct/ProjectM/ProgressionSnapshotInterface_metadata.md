Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AddprogressionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: BeginsnapshotApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: DeletesnapshotApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: EndsnapshotApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: InvalidProgressionsnapshotid
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: SubmitsnapshotApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddProgression:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02046FF0
		Ram Offset 0x1820481f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptions
			Default Value: 
	Method: BeginSnapshot:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x020470A0
		Ram Offset 0x1820482a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.ProgressionSnapshot.BeginSnapshotOptions
			Default Value: 
		Parameter 1:
			Name: outSnapshotId
			Type: System.UInt32
			Default Value: 
	Method: DeleteSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02047180
		Ram Offset 0x182048380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.ProgressionSnapshot.DeleteSnapshotOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.ProgressionSnapshot.OnDeleteSnapshotCallback
			Default Value: 
	Method: EndSnapshot:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x020472C0
		Ram Offset 0x1820484c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.ProgressionSnapshot.EndSnapshotOptions
			Default Value: 
	Method: SubmitSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020474B0
		Ram Offset 0x1820486b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.ProgressionSnapshot.OnSubmitSnapshotCallback
			Default Value: 
	Method: OnDeleteSnapshotCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02047370
		Ram Offset 0x182048570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSubmitSnapshotCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02047410
		Ram Offset 0x182048610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 