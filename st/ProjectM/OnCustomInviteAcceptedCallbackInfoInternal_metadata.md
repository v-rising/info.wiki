Type: Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_CustomInviteId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Payload
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04D21B20
		Ram Offset 0x184d22720
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04D21CF0
		Ram Offset 0x184d228f0
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04D21C00
		Ram Offset 0x184d22800
		Virtual Method Slot: 65535

	Method: get_CustomInviteId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04D21B90
		Ram Offset 0x184d22790
		Virtual Method Slot: 65535

	Method: get_Payload:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04D21C80
		Ram Offset 0x184d22880
		Virtual Method Slot: 65535
