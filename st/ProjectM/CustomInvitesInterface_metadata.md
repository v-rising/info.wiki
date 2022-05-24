Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AddnotifycustominviteacceptedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifycustominvitereceivedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FinalizeinviteApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: MaxPayloadLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 500

	Static Field: SendcustominviteApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetcustominviteApiLatest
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
	Method: AddNotifyCustomInviteAccepted:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04B82160
		Ram Offset 0x184b82d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.CustomInvites.AddNotifyCustomInviteAcceptedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallback
			Default Value: 
	Method: AddNotifyCustomInviteReceived:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04B822C0
		Ram Offset 0x184b82ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.CustomInvites.AddNotifyCustomInviteReceivedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallback
			Default Value: 
	Method: FinalizeInvite:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B82420
		Ram Offset 0x184b83020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptions
			Default Value: 
	Method: RemoveNotifyCustomInviteAccepted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B826B0
		Ram Offset 0x184b832b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyCustomInviteReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B82720
		Ram Offset 0x184b83320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: SendCustomInvite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B82790
		Ram Offset 0x184b83390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.CustomInvites.SendCustomInviteOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.CustomInvites.OnSendCustomInviteCallback
			Default Value: 
	Method: SetCustomInvite:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B828D0
		Ram Offset 0x184b834d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.CustomInvites.SetCustomInviteOptions
			Default Value: 
	Method: OnCustomInviteAcceptedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04B824D0
		Ram Offset 0x184b830d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnCustomInviteReceivedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04B82570
		Ram Offset 0x184b83170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSendCustomInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04B82610
		Ram Offset 0x184b83210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 