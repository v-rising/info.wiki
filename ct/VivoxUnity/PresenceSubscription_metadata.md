Type: VivoxUnity.Private.PresenceSubscription:
	Base Class: 
		System.Object

	Interfaces:
		VivoxUnity.IPresenceSubscription
		VivoxUnity.IKeyedItemNotifyPropertyChanged`1<VivoxUnity.AccountId>
		System.ComponentModel.INotifyPropertyChanged

	Field: _locations
		Type: VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IPresenceLocation,VivoxUnity.Private.PresenceLocation>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PropertyChanged
		Type: System.ComponentModel.PropertyChangedEventHandler
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <Key>k__BackingField
		Type: VivoxUnity.AccountId
		Offset in Defining Type: 0x20
		Has Default: False

	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03493020
		Ram Offset 0x183494220
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x034930C0
		Ram Offset 0x1834942c0
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: get_Key:
		Accessibility: Public
		Return Type: VivoxUnity.AccountId
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 4

	Method: UpdateLocation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03492DE0
		Ram Offset 0x183493fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uriWithTag
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: status
			Type: VivoxUnity.PresenceStatus
			Default Value: 
		Parameter 2:
			Name: message
			Type: System.String
			Default Value: 