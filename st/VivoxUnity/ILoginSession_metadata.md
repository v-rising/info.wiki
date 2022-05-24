Type: VivoxUnity.ILoginSession:
	Base Class: 
		

	Interfaces:
		VivoxUnity.IKeyedItemNotifyPropertyChanged`1<VivoxUnity.AccountId>
		System.ComponentModel.INotifyPropertyChanged

	Method: get_State:
		Accessibility: Public
		Return Type: VivoxUnity.LoginState
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 0

	Method: get_TransmissionType:
		Accessibility: Public
		Return Type: VivoxUnity.TransmissionMode
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 1

	Method: get_LoginSessionId:
		Accessibility: Public
		Return Type: VivoxUnity.AccountId
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 2

	Method: get_TTS:
		Accessibility: Public
		Return Type: VivoxUnity.ITextToSpeech
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 3

	Method: BeginLogin:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

		Parameter 0:
			Name: server
			Type: System.Uri
			Default Value: 
		Parameter 1:
			Name: accessToken
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: subscriptionMode
			Type: VivoxUnity.SubscriptionMode
			Default Value: 
		Parameter 3:
			Name: presenceSubscriptions
			Type: VivoxUnity.IReadOnlyHashSet`1<VivoxUnity.AccountId>
			Default Value: 
		Parameter 4:
			Name: blockedPresenceSubscriptions
			Type: VivoxUnity.IReadOnlyHashSet`1<VivoxUnity.AccountId>
			Default Value: 
		Parameter 5:
			Name: allowedPresenceSubscriptions
			Type: VivoxUnity.IReadOnlyHashSet`1<VivoxUnity.AccountId>
			Default Value: 
		Parameter 6:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndLogin:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: GetChannelSession:
		Accessibility: Public
		Return Type: VivoxUnity.IChannelSession
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

		Parameter 0:
			Name: channelId
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: DeleteChannelSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 7

		Parameter 0:
			Name: channelId
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: SetTransmissionMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 8

		Parameter 0:
			Name: mode
			Type: VivoxUnity.TransmissionMode
			Default Value: 
		Parameter 1:
			Name: singleChannel
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: Logout:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 9
