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
	Method: AddNotifyCustomInviteAccepted:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x02AE19A0
		Ram Offset 0x182ae2ba0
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
		File Offset 0x02AE1B00
		Ram Offset 0x182ae2d00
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
		File Offset 0x02AE1C60
		Ram Offset 0x182ae2e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.CustomInvites.FinalizeInviteOptions
			Default Value: 
	Method: RemoveNotifyCustomInviteAccepted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE1EF0
		Ram Offset 0x182ae30f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyCustomInviteReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE1F60
		Ram Offset 0x182ae3160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: SendCustomInvite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE1FD0
		Ram Offset 0x182ae31d0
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
		File Offset 0x02AE2110
		Ram Offset 0x182ae3310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.CustomInvites.SetCustomInviteOptions
			Default Value: 
	Method: OnCustomInviteAcceptedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02AE1D10
		Ram Offset 0x182ae2f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnCustomInviteReceivedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02AE1DB0
		Ram Offset 0x182ae2fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSendCustomInviteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02AE1E50
		Ram Offset 0x182ae3050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 