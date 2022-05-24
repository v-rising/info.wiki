Type: VivoxUnity.Private.PresenceLocation:
	Base Class: 
		System.Object

	Interfaces:
		VivoxUnity.IPresenceLocation
		VivoxUnity.IKeyedItemNotifyPropertyChanged`1<System.String>
		System.ComponentModel.INotifyPropertyChanged

	Field: _currentPresence
		Type: VivoxUnity.Presence
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PropertyChanged
		Type: System.ComponentModel.PropertyChangedEventHandler
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <Key>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <Subscription>k__BackingField
		Type: VivoxUnity.IPresenceSubscription
		Offset in Defining Type: 0x30
		Has Default: False

	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01971790
		Ram Offset 0x181972390
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01971830
		Ram Offset 0x181972430
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01971750
		Ram Offset 0x181972350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
	Method: get_Key:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 4

	Method: set_CurrentPresence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019718D0
		Ram Offset 0x1819724d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.Presence
			Default Value: 
	Method: set_Subscription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.IPresenceSubscription
			Default Value: 