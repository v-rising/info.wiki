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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: DeleteData:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04819150
		Ram Offset 0x184819d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04819200
		Ram Offset 0x184819e00
		Virtual Method Slot: 65535

	Method: SetData:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04819210
		Ram Offset 0x184819e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.PresenceModificationSetDataOptions
			Default Value: 
	Method: SetJoinInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048192C0
		Ram Offset 0x184819ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.PresenceModificationSetJoinInfoOptions
			Default Value: 
	Method: SetRawRichText:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04819370
		Ram Offset 0x184819f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.PresenceModificationSetRawRichTextOptions
			Default Value: 
	Method: SetStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04819420
		Ram Offset 0x18481a020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Presence.PresenceModificationSetStatusOptions
			Default Value: 