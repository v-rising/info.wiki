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
		File Offset 0x04A2F4D0
		Ram Offset 0x184a300d0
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
		File Offset 0x04A2FEF0
		Ram Offset 0x184a30af0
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
		File Offset 0x04A2FCE0
		Ram Offset 0x184a308e0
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
		File Offset 0x04A2F0A0
		Ram Offset 0x184a2fca0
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
		File Offset 0x04A2EFB0
		Ram Offset 0x184a2fbb0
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
		File Offset 0x04A2F1C0
		Ram Offset 0x184a2fdc0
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
		File Offset 0x04A2EE80
		Ram Offset 0x184a2fa80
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
		File Offset 0x04A2EC00
		Ram Offset 0x184a2f800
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
		File Offset 0x04A2ED10
		Ram Offset 0x184a2f910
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
		File Offset 0x04A2E9C0
		Ram Offset 0x184a2f5c0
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
		File Offset 0x04A2EAE0
		Ram Offset 0x184a2f6e0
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
		File Offset 0x04A2F450
		Ram Offset 0x184a30050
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
		File Offset 0x04A2EDE0
		Ram Offset 0x184a2f9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: CreateStringAttribute:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeDataValue
		File Offset 0x04A2FC70
		Ram Offset 0x184a30870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: CreateInt64Attribute:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeDataValue
		File Offset 0x04A2F3A0
		Ram Offset 0x184a2ffa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: CreateDoubleAttribute:
		Accessibility: Private
		Return Type: Epic.OnlineServices.Sessions.AttributeDataValue
		File Offset 0x04A2F2F0
		Ram Offset 0x184a2fef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 