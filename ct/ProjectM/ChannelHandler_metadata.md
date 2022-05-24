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
		File Offset 0x023E06F0
		Ram Offset 0x1823e18f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_ChannelConnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E09F0
		Ram Offset 0x1823e1bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_ChannelConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E0630
		Ram Offset 0x1823e1830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_ChannelConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E0930
		Ram Offset 0x1823e1b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_ChannelDisconnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E0870
		Ram Offset 0x1823e1a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_ChannelDisconnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E0B70
		Ram Offset 0x1823e1d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: add_ChannelDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E07B0
		Ram Offset 0x1823e19b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: remove_ChannelDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E0AB0
		Ram Offset 0x1823e1cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.IChannelSession>
			Default Value: 
	Method: Subscribe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E04F0
		Ram Offset 0x1823e16f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: Unsubscribe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E0590
		Ram Offset 0x1823e1790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelConnecting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023E0080
		Ram Offset 0x1823e1280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelConnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023E0010
		Ram Offset 0x1823e1210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelDisconnecting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023E01E0
		Ram Offset 0x1823e13e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023E00F0
		Ram Offset 0x1823e12f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelStatePropertyChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023E0250
		Ram Offset 0x1823e1450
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
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
