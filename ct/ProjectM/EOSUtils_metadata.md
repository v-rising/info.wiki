Type: ProjectM.Auth.EOSUtils:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Auth.EOSUtils/<>c__DisplayClass0_0
		ProjectM.Auth.EOSUtils/<>c

	Method: CreateSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F7A20
		Ram Offset 0x1824f8c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformInterface
			Type: Epic.OnlineServices.Platform.PlatformInterface
			Default Value: 
		Parameter 1:
			Name: sessionName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: setNextSessionUpdate
			Type: System.Action`1<System.Double>
			Default Value: 
	Method: SearchSessions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F8440
		Ram Offset 0x1824f9640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformInterface
			Type: Epic.OnlineServices.Platform.PlatformInterface
			Default Value: 
		Parameter 1:
			Name: onSearchResult
			Type: System.Action
			Default Value: 
	Method: InviteToSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F8230
		Ram Offset 0x1824f9430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformInterface
			Type: Epic.OnlineServices.Platform.PlatformInterface
			Default Value: 
		Parameter 1:
			Name: targetUserId
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: CreateCustomAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions
		File Offset 0x024F75F0
		Ram Offset 0x1824f87f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: advertise
			Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
			Default Value: 
	Method: CreateCustomAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions
		File Offset 0x024F7500
		Ram Offset 0x1824f8700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: advertise
			Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
			Default Value: 
	Method: CreateCustomAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions
		File Offset 0x024F7710
		Ram Offset 0x1824f8910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int64
			Default Value: 
		Parameter 2:
			Name: advertise
			Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
			Default Value: 
	Method: CreateCustomAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions
		File Offset 0x024F73D0
		Ram Offset 0x1824f85d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Double
			Default Value: 
		Parameter 2:
			Name: advertise
			Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
			Default Value: 
	Method: CreateAttributeData:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeData
		File Offset 0x024F7150
		Ram Offset 0x1824f8350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: CreateAttributeData:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeData
		File Offset 0x024F7260
		Ram Offset 0x1824f8460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.String
			Default Value: 
	Method: CreateAttributeData:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeData
		File Offset 0x024F6F10
		Ram Offset 0x1824f8110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: CreateAttributeData:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeData
		File Offset 0x024F7030
		Ram Offset 0x1824f8230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Double
			Default Value: 
	Method: CreateSessionModificationAddAttributeOptions:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions
		File Offset 0x024F79A0
		Ram Offset 0x1824f8ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: advertise
			Type: Epic.OnlineServices.Sessions.SessionAttributeAdvertisementType
			Default Value: 
		Parameter 1:
			Name: attributeData
			Type: Epic.OnlineServices.Sessions.AttributeData
			Default Value: 
	Method: CreateBoolAttribute:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeDataValue
		File Offset 0x024F7330
		Ram Offset 0x1824f8530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: CreateStringAttribute:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeDataValue
		File Offset 0x024F81C0
		Ram Offset 0x1824f93c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: CreateInt64Attribute:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeDataValue
		File Offset 0x024F78F0
		Ram Offset 0x1824f8af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: CreateDoubleAttribute:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeDataValue
		File Offset 0x024F7840
		Ram Offset 0x1824f8a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 