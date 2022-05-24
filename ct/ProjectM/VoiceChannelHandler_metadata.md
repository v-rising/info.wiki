Type: ProjectM.VoiceChannelHandler:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.VoiceChannelHandler/<>c__DisplayClass18_0

	Static Field: VoiceChannelConnecting
		Type: System.Action`1<VivoxUnity.IChannelSession>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: VoiceChannelConnected
		Type: System.Action`1<VivoxUnity.IChannelSession>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: VoiceChannelDisconnecting
		Type: System.Action`1<VivoxUnity.IChannelSession>
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: VoiceChannelDisconnected
		Type: System.Action`1<VivoxUnity.IChannelSession>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: add_VoiceChannelConnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027238F0
		Ram Offset 0x182724af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_VoiceChannelConnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723BF0
		Ram Offset 0x182724df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_VoiceChannelConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723830
		Ram Offset 0x182724a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_VoiceChannelConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723B30
		Ram Offset 0x182724d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_VoiceChannelDisconnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723A70
		Ram Offset 0x182724c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_VoiceChannelDisconnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723D70
		Ram Offset 0x182724f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_VoiceChannelDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027239B0
		Ram Offset 0x182724bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_VoiceChannelDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723CB0
		Ram Offset 0x182724eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: Subscribe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027235B0
		Ram Offset 0x1827247b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: Unsubscribe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723790
		Ram Offset 0x182724990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnAudioChannelConnecting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02723200
		Ram Offset 0x182724400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnAudioChannelConnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02723190
		Ram Offset 0x182724390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnAudioChannelDisconnecting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027232F0
		Ram Offset 0x1827244f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnAudioChannelDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02723270
		Ram Offset 0x182724470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: ToggleAudioChannelActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02723650
		Ram Offset 0x182724850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
		Parameter 1:
			Name: join
			Type: System.Boolean
			Default Value: 
	Method: OnChannelAudioPropertyChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02723360
		Ram Offset 0x182724560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sender
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: propArgs
			Type: System.ComponentModel.PropertyChangedEventArgs
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
