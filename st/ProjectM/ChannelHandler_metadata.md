Type: ProjectM.ChannelHandler:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: ChannelConnecting
		Type: System.Action`1<VivoxUnity.IChannelSession>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ChannelConnected
		Type: System.Action`1<VivoxUnity.IChannelSession>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: ChannelDisconnecting
		Type: System.Action`1<VivoxUnity.IChannelSession>
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: ChannelDisconnected
		Type: System.Action`1<VivoxUnity.IChannelSession>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: add_ChannelConnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0080
		Ram Offset 0x1849b0c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_ChannelConnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0380
		Ram Offset 0x1849b0f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_ChannelConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AFFC0
		Ram Offset 0x1849b0bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_ChannelConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B02C0
		Ram Offset 0x1849b0ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_ChannelDisconnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0200
		Ram Offset 0x1849b0e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_ChannelDisconnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0500
		Ram Offset 0x1849b1100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_ChannelDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0140
		Ram Offset 0x1849b0d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_ChannelDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0440
		Ram Offset 0x1849b1040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: Subscribe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AFE80
		Ram Offset 0x1849b0a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: Unsubscribe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AFF20
		Ram Offset 0x1849b0b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelConnecting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049AFA10
		Ram Offset 0x1849b0610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelConnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049AF9A0
		Ram Offset 0x1849b05a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelDisconnecting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049AFB70
		Ram Offset 0x1849b0770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049AFA80
		Ram Offset 0x1849b0680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelStatePropertyChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049AFBE0
		Ram Offset 0x1849b07e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sender
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: channelArgs
			Type: System.ComponentModel.PropertyChangedEventArgs
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
