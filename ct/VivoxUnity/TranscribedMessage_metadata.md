Type: VivoxUnity.Private.TranscribedMessage:
	Base Class: 
		System.Object

	Interfaces:
		VivoxUnity.ITranscribedMessage
		VivoxUnity.IKeyedItemNotifyPropertyChanged`1<System.String>
		System.ComponentModel.INotifyPropertyChanged

	Field: PropertyChanged
		Type: System.ComponentModel.PropertyChangedEventHandler
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <Key>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <ReceivedTime>k__BackingField
		Type: System.DateTime
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <Message>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <Language>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <ChannelSession>k__BackingField
		Type: VivoxUnity.IChannelSession
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <Sender>k__BackingField
		Type: VivoxUnity.AccountId
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <FromSelf>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034949B0
		Ram Offset 0x183495bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sender
			Type: VivoxUnity.AccountId
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: language
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
		Parameter 5:
			Name: fromSelf
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: receivedTime
			Type: System.Nullable`1<System.DateTime>
			Default Value: 
	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03494AD0
		Ram Offset 0x183495cd0
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03494B70
		Ram Offset 0x183495d70
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: get_Key:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 4

	Method: set_Key:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ReceivedTime:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD82D0
		Ram Offset 0x181dd94d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.DateTime
			Default Value: 
	Method: set_Message:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Language:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ChannelSession:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81BA0
		Ram Offset 0x180c82da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: set_Sender:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81B80
		Ram Offset 0x180c82d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.AccountId
			Default Value: 
	Method: set_FromSelf:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01305CE0
		Ram Offset 0x181306ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 