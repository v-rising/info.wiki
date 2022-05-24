Type: Epic.OnlineServices.Presence.PresenceModification:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: PresencemodificationDatarecordidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: PresencemodificationDeletedataApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: PresencemodificationJoininfoMaxLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 255

	Static Field: PresencemodificationSetdataApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: PresencemodificationSetjoininfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: PresencemodificationSetrawrichtextApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: PresencemodificationSetstatusApiLatest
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
	Method: DeleteData:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0203EB80
		Ram Offset 0x18203fd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203EC30
		Ram Offset 0x18203fe30
		Virtual Method Slot: 65535

	Method: SetData:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0203EC40
		Ram Offset 0x18203fe40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.PresenceModificationSetDataOptions
			Default Value: 
	Method: SetJoinInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0203ECF0
		Ram Offset 0x18203fef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.PresenceModificationSetJoinInfoOptions
			Default Value: 
	Method: SetRawRichText:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0203EDA0
		Ram Offset 0x18203ffa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.PresenceModificationSetRawRichTextOptions
			Default Value: 
	Method: SetStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0203EE50
		Ram Offset 0x182040050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.PresenceModificationSetStatusOptions
			Default Value: 