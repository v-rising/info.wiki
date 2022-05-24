Type: VivoxUnity.IChannelSession:
	Base Class: 
		

	Interfaces:
		VivoxUnity.IKeyedItemNotifyPropertyChanged`1<VivoxUnity.ChannelId>
		System.ComponentModel.INotifyPropertyChanged

	Method: get_SessionHandle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 0

	Method: get_AudioState:
		Accessibility: Public
		Return Type: VivoxUnity.ConnectionState
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 1

	Method: get_TextState:
		Accessibility: Public
		Return Type: VivoxUnity.ConnectionState
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 2

	Method: get_ChannelState:
		Accessibility: Public
		Return Type: VivoxUnity.ConnectionState
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 3

	Method: get_Participants:
		Accessibility: Public
		Return Type: VivoxUnity.IReadOnlyDictionary`2<System.String, VivoxUnity.IParticipant>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: get_Channel:
		Accessibility: Public
		Return Type: VivoxUnity.ChannelId
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

	Method: BeginConnect:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

		Parameter 0:
			Name: connectAudio
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: connectText
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: switchTransmission
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: accessToken
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndConnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 7

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 8

		Parameter 0:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: BeginSetAudioConnected:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 9

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: switchTransmission
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndSetAudioConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 10

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: Set3DPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 11

		Parameter 0:
			Name: speakerPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: listenerPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: listenerAtOrient
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: listenerUpOrient
			Type: UnityEngine.Vector3
			Default Value: 