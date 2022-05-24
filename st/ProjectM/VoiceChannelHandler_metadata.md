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
		File Offset 0x04A6BC40
		Ram Offset 0x184a6c840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_VoiceChannelConnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6BF40
		Ram Offset 0x184a6cb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_VoiceChannelConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6BB80
		Ram Offset 0x184a6c780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_VoiceChannelConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6BE80
		Ram Offset 0x184a6ca80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_VoiceChannelDisconnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6BDC0
		Ram Offset 0x184a6c9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_VoiceChannelDisconnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6C0C0
		Ram Offset 0x184a6ccc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_VoiceChannelDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6BD00
		Ram Offset 0x184a6c900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_VoiceChannelDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6C000
		Ram Offset 0x184a6cc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: Subscribe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6B900
		Ram Offset 0x184a6c500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: Unsubscribe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6BAE0
		Ram Offset 0x184a6c6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnAudioChannelConnecting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A6B550
		Ram Offset 0x184a6c150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnAudioChannelConnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A6B4E0
		Ram Offset 0x184a6c0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnAudioChannelDisconnecting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A6B640
		Ram Offset 0x184a6c240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnAudioChannelDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A6B5C0
		Ram Offset 0x184a6c1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: ToggleAudioChannelActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6B9A0
		Ram Offset 0x184a6c5a0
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
		File Offset 0x04A6B6B0
		Ram Offset 0x184a6c2b0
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
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
