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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddProgression:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048246F0
		Ram Offset 0x1848252f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptions
			Default Value: 
	Method: BeginSnapshot:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048247A0
		Ram Offset 0x1848253a0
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
		File Offset 0x04824880
		Ram Offset 0x184825480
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
		File Offset 0x048249C0
		Ram Offset 0x1848255c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.ProgressionSnapshot.EndSnapshotOptions
			Default Value: 
	Method: SubmitSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04824BB0
		Ram Offset 0x1848257b0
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
		File Offset 0x04824A70
		Ram Offset 0x184825670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSubmitSnapshotCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04824B10
		Ram Offset 0x184825710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 